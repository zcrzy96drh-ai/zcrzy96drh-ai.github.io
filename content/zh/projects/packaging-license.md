---
title: "让它能被装上，再让它能被管住：平台的打包与授权"
date: "2026-11-30"
draft: false
summary: "把本地程序做成能双击安装的离线包，再配一套云端授权——便携运行时、wheels 版本匹配、非对称验签，以及一个只在客户机上出现的启动崩溃。"
ShowToc: true
---

## 核心功能与演示

- 按客户勾选的功能裁剪，生成可双击安装的离线包
- 包内自带便携 Python 运行时与全部依赖，安装过程零联网
- 云端授权服务：试用登记、激活、解绑、用量上报、版本下发
- 副本状态机：试用 / 已激活 / 被锁死，换机走人工审批

{{< figure src="/images/packaging/01-build-center.webp" caption="打包中心：配置客户要的功能、生成交付包" >}}

{{< figure src="/images/packaging/02-usage-doc.webp" caption="随包的使用说明：安装、首次启动、模型配置三段" >}}

## 技术架构

三层：

```
母平台           packager.py + routers/packaging.py
                 代码快照 → 注入配置 → 下载运行时 → 下 wheels → 出 zip
副本客户端       license_client.py + license_verifier.py
                 启动时读 license.dat、联网校验、验签、状态机
云端             CloudBase HTTP 云函数（index.js）
                 11 个动作：activate / deactivate / report / trial-start /
                 unbind-* / status / feedback / error-report / version
```

数据落 PostgreSQL，限流与冷却用 5 个 RPC 实现。

关键设计：**客户端能验不能签。** 签名用 RSA-2048，私钥在云端，公钥内嵌在客户端。

## 开发过程（复盘式）

### 第一步：一个不联网也能装的包

最省事的方案是做一个安装程序，但客户机可能没有网络，也可能装不上任何东西。最后选了一个笨办法：把运行环境整个带上。

包里三样东西：一份裁剪过的代码副本、一个便携的 Python 运行时、一个装满依赖的 wheels 目录。安装脚本只做一件事——用自带的解释器从本地目录装依赖。

### 第二步：wheels 的平台匹配

打包机和客户机不是同一台机器。我的机器是 Intel 芯片、Python 3.9；客户机是 Apple Silicon、Python 3.11。依赖如果按打包机的环境去下载，拿到的是 x86_64 加 cp39 的包——在客户机上，一个都装不上。

更糟的是安装会在中途失败，看起来像是网络问题。

修法是下载时显式指定目标环境：目标 Python 版本、目标 ABI、以及一整套平台标记。另外留了兜底：只有源码包的依赖就地编译成 wheel，不让客户机现场编译——那需要编译器，客户机不一定有。

### 第三步：功能裁剪做成运行期开关

同一份代码卖给不同的人，能用的功能不一样。如果靠维护多套分支，会立刻失控。

所以做成运行期开关：功能清单打包时确定，写进签名的授权文件，程序启动时读它决定哪些入口显示、哪些接口放行。代码只有一份，差异全在数据里。

### 第四步：状态机和绕过路径

授权状态机三个状态：试用、已激活、被锁死。机器码第一次联网登记时与服务端绑定，换机走人工审批——自动解绑等于没有限制。

后来补了一个漏洞：如果本地授权文件被删掉，程序会认为这是新机器，重新开始试用。只要定期删文件就能永久免费。

## 关键难点与解决

### 一、哪些东西绝不能进交付包

注入配置的那一段有个值得说的细节。审查时抓到一个严重的：一个管理整个授权数据库的密钥，被复制进了每一个交付包。

```python
def _inject_env(dest: Path, config: dict) -> None:
    """副本 .env：最小必要配置（母平台 .env 不进副本）。

    第九轮审查修复：CLOUDBASE_APIKEY（环境级 API Key = 整个激活服务
    数据库的管理 Bearer）此前被一并抄进副本 .env——副本侧零消费方，
    却等于把云库控制权随包发给每个客户。已移除，_make_zip 有负向断言防回归。
    """
```

修掉之后加了负向断言——打包产物里如果再次出现这个键，打包直接失败。

### 二、为什么必须是非对称签名

授权服务要回答客户端的问题：这个激活码有效吗、还能用几天、有没有超限。客户端要能确认这个回答没被伪造。

最直觉的做法是两边共用一个密钥——但这在分发场景里是错的，因为密钥会随包发出去。客户拿到包就拿到了密钥，想伪造什么就伪造什么。

所以必须用非对称。客户端这边没有引第三方密码学库，直接用标准库做模幂运算，按 PKCS#1 v1.5 的格式解开签名再比对：

```python
RESP_PUB_N = int(...)   # 内嵌公钥模数
RESP_PUB_E = 65537

def _verify_resp(resp, nonce: str) -> bool:
    """校验服务端响应签名。要求：sig 存在且为有效 RSA 签名 + nonce 回显一致。
    载荷 = 响应体去掉 sig 后的全部字段（含 nonce/ts），稳定序列化后验签。"""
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

代码不长，但每个字节的偏移都要对，错一位就是验签失败。

### 三、签名要绑路径

签名串里绑三样东西：请求路径、时间戳、随机数。

绑路径是后来的修正。早期版本只签请求体，结果是同一个签名在五分钟内可以拿去调另一个接口——比如用激活接口的签名去调解绑接口。绑上路径之后，签名和端点一一对应。

### 四、删文件绕过试用

修法是在打包时给副本写两个标记：一个文件、一个环境变量，两个都写。启动时如果发现是副本但没有授权文件，直接拒绝启动，而不是退回试用：

```python
lines = [
    "# 副本 .env（打包中心生成）",
    # 交付副本标记（请勿修改）——与根文件 `.licensee_copy` 双重写入；
    # license.dat 缺失时副本据此 fail-closed 拒启
    "LICENSEE_COPY=1",
    ...
]
```

这个判断必须 fail-closed——宁可误杀一个正常用户，也不能让绕过路径存在。

### 五、一个只在客户机上出现的崩溃

有一个启动失败困扰了很久：在我这边一切正常，在客户机上双击就崩，日志里只有一行 `Bad file descriptor`。

排查两轮都没找到。第一轮怀疑虚拟环境的启动器环境变量残留；第二轮怀疑压缩包解压丢了权限。都不是。

最后补上子进程的 stderr 捕获才看到真相：崩溃发生在 Python 解释器初始化的最早期，还没执行到任何业务代码。继续往前追，发现父进程的 0 号文件描述符已经处于失效状态——它是从一个已经被回收的终端继承来的。这个坏掉的描述符被传给子进程，新启动的 Python 一碰就崩。

```python
# 所有跑 Python 的子进程统一 stdin=subprocess.DEVNULL，
# 不让它继承父进程的 fd0
subprocess.run(cmd, stdin=subprocess.DEVNULL, ...)
```

教训不是「要捕获 stderr」——那只是手段。真正的教训是：当一个问题只能靠猜的时候，说明观测手段不够，该先去补观测，而不是继续猜。

## 测试与部署

授权服务部署在 CloudBase 的 HTTP 云函数上，配 PostgreSQL。

生产验收是一套 24 组的自动化脚本，覆盖正常激活、无签名、产品不匹配、码冷却、用量上报、注销、注销后激活、解绑全链路、响应验签等。

部署踩过的坑现在都还记得：

- 入口必须监听指定端口，不是随便一个
- 启动脚本要有可执行位，否则平台根本不会执行它
- 压缩包不能用 Finder 右键压缩，会带入额外的元数据目录
- 函数超时默认值往往不够，至少要给到六十秒
- **代码改完必须重新部署，否则线上跑的还是旧版本**

最后一条我在第一次修 bug 时就栽了：改完代码、重启本地服务、测试通过，然后以为上线了——实际上线上还是三天前的版本。

还有一条验收方法上的教训。部署完成后我测了「不带签名应该返回 401」，通过了，就认为部署成功。结果成功路径上有一个变量在使用之前才声明，导致所有正常请求都返回 500，坏了一整天。

从那以后，部署验收的标准变成：跑完整脚本，包括成功路径。只测失败路径，等于没测。

## 总结与未来规划

第一份正式包发给客户后，我收到的问题是「打开之后没有可用模型」。

查下来不是授权问题，是配置保存的问题：某一种 API 策略下允许客户自己填密钥，但保存逻辑只在「内置密钥」模式下才会把密钥写进去。客户选了另一种策略、填了密钥、点了保存，界面上显示已保存，实际存的是空字符串。

界面上看不出来的失败最难查。后来给这类地方都补了一条规则：保存成功不代表保存生效，回读一次确认。

后续想做的事：密钥轮换（首次对外发布前执行）、把打包器的试跑验证接到 CI、云端授权的灰度发布能力。

---
