---
title: "First Make It Installable, Then Make It Accountable: Packaging and Licensing"
date: "2026-11-30"
draft: false
summary: "Turning a local program into an offline package that installs with a double click, and adding cloud licensing on top—portable runtime, wheel version matching, asymmetric signature verification, and a startup crash that appeared only on a customer's machine."
ShowToc: true
---

## Core Features

- Feature selection per customer, producing an offline package that installs with a double click
- The package carries a portable Python runtime and all dependencies; installation requires no network
- Cloud licensing service: trial registration, activation, unbinding, usage reporting, version delivery
- A replica state machine—trial, activated, locked—with machine changes handled by manual approval

{{< figure src="/images/packaging/01-build-center.webp" caption="Packaging centre: select the features a customer needs and generate a delivery package" >}}

{{< figure src="/images/packaging/02-usage-doc.webp" caption="Usage guide shipped with the package: installation, first launch, model configuration" >}}

## Architecture

Three layers:

```
Mother platform     packager.py + routers/packaging.py
                    Code snapshot -> config injection -> runtime download -> wheels -> zip
Replica client      license_client.py + license_verifier.py
                    Reads license.dat at startup, checks in online, verifies signatures, state machine
Cloud               CloudBase HTTP cloud function (index.js)
                    11 actions: activate / deactivate / report / trial-start /
                    unbind-* / status / feedback / error-report / version
```

Data is stored in PostgreSQL, with rate limiting and cooldown implemented as five stored procedures.

The key design decision: **the client can verify but cannot sign.** Signatures use RSA-2048; the private key lives in the cloud and the public key is embedded in the client.

## Development Process

### Step one: a package that installs without a network

The simplest approach would be an installer, but the customer's machine may have no network and may not accept any installation. The chosen solution is a blunt one: carry the entire runtime with the package.

Three things go in the package: a trimmed code copy, a portable Python runtime, and a wheels directory containing every dependency. The installation script does one thing—use the bundled interpreter to install from the local directory.

### Step two: matching wheels to the target platform

The build machine and the customer machine are not the same. Mine is an Intel chip on Python 3.9; the customer's is Apple Silicon on Python 3.11. Downloading dependencies according to the build environment yields x86_64 cp39 wheels, none of which will install on the customer's machine.

Worse, installation fails partway through and looks like a network problem.

The fix is to specify the target environment explicitly when downloading: target Python version, target ABI, and a full set of platform tags. A fallback was also added: a dependency available only as a source distribution is compiled to a wheel at build time, so the customer's machine need not compile it—that requires a compiler, which may not be present.

### Step three: feature selection as a runtime switch

The same code sold to different customers exposes different features. Maintaining multiple branches would get out of hand immediately.

Feature selection is therefore a runtime switch: the feature list is fixed when the package is built, written into a signed licence file, and read at startup to decide which entry points are displayed and which endpoints are permitted. There is one codebase; all differences live in data.

### Step four: the state machine and its bypass

The licence state machine has three states: trial, activated, and locked. The machine code is bound to the server on the first online registration, and a machine change requires manual approval—automatic unbinding would amount to no restriction at all.

A loophole was later closed: if the local licence file was deleted, the program treated the machine as new and restarted the trial. Deleting the file periodically would have provided indefinite free use.

## Key Difficulties and Solutions

### 1. What must never enter a delivery package

One detail in the configuration-injection code is worth describing. A review caught a serious problem: a key that administers the entire licensing database was being copied into every delivery package.

```python
def _inject_env(dest: Path, config: dict) -> None:
    """Replica .env: minimal necessary configuration (the mother platform's .env never enters the replica).

    Ninth review fix: CLOUDBASE_APIKEY (the environment-level API key, i.e. the admin
    bearer for the whole licensing database) had been copied into the replica .env as well—
    nothing on the replica side consumes it, yet it hands control of the cloud database to
    every customer. Removed; _make_zip carries a negative assertion to prevent regression.
    """
```

After the fix, a negative assertion was added: if that key appears in a build product again, the build fails outright.

### 2. Why the signature must be asymmetric

The licensing service has to answer the client's questions: is this activation code valid, how many days remain, has a limit been exceeded. The client must be able to confirm that the answer has not been forged.

The intuitive approach is a shared secret used by both sides—but that is wrong in a distribution scenario, because the key travels with the package. Once a customer has the package, they have the key and can forge anything.

Asymmetric cryptography is therefore required. The client pulls in no third-party cryptography library; it performs modular exponentiation with the standard library and unpacks the signature in PKCS#1 v1.5 format:

```python
RESP_PUB_N = int(...)   # Embedded public key modulus
RESP_PUB_E = 65537

def _verify_resp(resp, nonce: str) -> bool:
    """Verify the signature on a server response. Requires a valid RSA signature over the
    response body with the sig field removed, stably serialised, plus a matching nonce echo."""
    if not isinstance(resp, dict):
        return False
    sig_b64 = resp.get("sig")
    if not sig_b64 or not isinstance(sig_b64, str):
        return False
    body = {k: v for k, v in resp.items() if k != "sig"}
    if str(body.get("nonce") or "") != nonce:
        return False
    raw = json.dumps(body, sort_keys=True, separators=(",", ":"),
                     ensure_ascii=False).encode("utf-8")
    try:
        sig = base64.b64decode(sig_b64, validate=True)
    except Exception:
        return False
    n_bytes = (RESP_PUB_N.bit_length() + 7) // 8
    if len(sig) != n_bytes:
        return False
    try:
        em = pow(int.from_bytes(sig, "big"), RESP_PUB_E, RESP_PUB_N).to_bytes(n_bytes, "big")
    except Exception:
        return False
    digest_info = _SHA256_DIGESTINFO + hashlib.sha256(raw).digest()
    pad_len = n_bytes - len(digest_info) - 3
    if pad_len < 8:
        return False
    expect = b"\x00\x01" + b"\xff" * pad_len + b"\x00" + digest_info
    return hmac.compare_digest(em, expect)
```

The code is not long, but every byte offset must be correct; a single error means verification fails.

### 3. The signature must bind the path

The signed string binds three things: the request path, a timestamp, and a random value.

Binding the path was a later correction. Early versions signed only the request body, with the consequence that the same signature could be used to call a different endpoint within five minutes—for example, a signature issued for the activation endpoint could be replayed against the unbinding endpoint. Once the path is bound, a signature corresponds to exactly one endpoint.

### 4. Bypassing the trial by deleting a file

The fix writes two markers into the replica at packaging time: a file and an environment variable. At startup, if the installation is a replica but no licence file exists, it refuses to start rather than falling back to the trial:

```python
lines = [
    "# Replica .env (generated by the packaging centre)",
    # Delivery-replica marker (do not modify)—written alongside the root `.licensee_copy` file;
    # if license.dat is missing, the replica fails closed on this basis
    "LICENSEE_COPY=1",
    ...
]
```

This decision must fail closed—better to reject a legitimate user than to leave a bypass in place.

### 5. A crash that appeared only on the customer's machine

One startup failure proved elusive: everything worked on my machine, but on the customer's machine a double click crashed with a single line in the log, `Bad file descriptor`.

Two rounds of investigation found nothing. The first suspected leftover launcher environment variables in the virtual environment; the second suspected that the archive had lost file permissions during extraction. Neither was correct.

The truth emerged only after stderr from the child process was captured: the crash occurred at the earliest stage of Python interpreter initialisation, before any application code ran. Tracing further back, the parent process's file descriptor 0 was already invalid—it had been inherited from a terminal that had been reclaimed. That broken descriptor was passed to the child, and the newly started Python crashed on contact with it.

```python
# Every Python subprocess receives stdin=subprocess.DEVNULL,
# so it never inherits the parent's fd0
subprocess.run(cmd, stdin=subprocess.DEVNULL, ...)
```

The lesson is not "capture stderr"—that is merely the technique. The real lesson is that when a problem can only be guessed at, the observation tools are insufficient; improve the observation rather than continuing to guess.

## Testing and Deployment

The licensing service is deployed as a CloudBase HTTP cloud function with PostgreSQL behind it.

Production acceptance is a suite of twenty-four automated cases, covering normal activation, missing signature, product mismatch, code cooldown, usage reporting, deactivation, activation after deactivation, the full unbinding flow, and response signature verification.

The deployment pitfalls are still memorable:

- The entry point must listen on the specified port, not an arbitrary one
- The bootstrap script must have the executable bit set, or the platform will not run it at all
- The archive must not be compressed with Finder's context menu, which adds an extra metadata directory
- The default function timeout is usually too short; sixty seconds is the minimum here
- **Code changes must be redeployed, or the live version remains the old one**

The last item caught me on the first bug fix: the code was changed, the local service restarted, the tests passed, and the change was assumed to be live—while production was still running a version three days old.

There is also a lesson about acceptance method. After deployment I tested that an unsigned request returns 401, it passed, and deployment was declared successful. In fact a variable on the success path was used before it was declared, so every legitimate request returned 500 and the service was broken for a full day.

Since then the standard for deployment acceptance has been to run the complete script, including the success path. Testing only the failure path amounts to no test at all.

## Conclusion

After the first official package was delivered, the reported problem was "there is no available model after opening".

The cause was not licensing but configuration saving: under one API policy the customer is permitted to enter their own key, but the save logic only wrote the key in "built-in key" mode. The customer selected the other policy, entered a key, and pressed save; the interface reported success while an empty string was stored.

Failures that are invisible in the interface are the hardest to diagnose. A rule was subsequently applied to all such places: success on save does not mean the value took effect; read it back once to confirm.

Planned work: key rotation (to be carried out before the first public release), connecting the packager's trial-run verification to CI, and canary release capability for cloud licensing.
