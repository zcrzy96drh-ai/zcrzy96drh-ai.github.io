---
title: "Reading a Hundred Pages of Rules Into One Table: Building Saiyi"
date: "2026-11-02"
draft: false
summary: "A teacher uploads a competition rulebook and gets back a parsed rule card, a competition plan, and a teaching plan. The hard part is not generation; it is getting the machine to actually understand the rules—clause numbering, time limits, and false positives that are more damaging than missed detections."
ShowToc: true
---

## Core Features

- Upload a rulebook; the track and event details are identified automatically
- Rule card: tasks, point values, time limits, scoring conditions, prohibited items
- Competition plan: a plan structure generated according to the track
- Teaching plan: lesson division, timeline, key and difficult points
- Export to Word (13 tables, sectioned headers, page-number fields) and PDF

{{< figure src="/images/saiyi/02-result.webp" caption="Generated output: three-part structure on the left, rule card on the right" >}}

{{< figure src="/images/saiyi/03-export.webp" caption="Exported Word document: 13 tables, sectioned headers, page-number fields" >}}

## Architecture

```
app/server/
  index.ts       Express routes (upload/generate/progress/result/export/...)
  parse/         pdf.ts (pdfjs), office.ts (JSZip), text.ts -> track detection in index.ts
  prompts.ts     Three-stage prompts
  validate.ts    All validation (graded: error blocks, warn only reports)
  generate.ts    Three-stage sequential orchestration and constant backfill
  rules.ts       Time-limit parsing, time budgeting, task-name normalisation
  export.ts      DOCX generation
  pdf.ts         LibreOffice conversion (serial gate and output verification)
  compile.ts     Real C++14 link check
app/web/src/App.tsx   Single-file React frontend
```

Stack: Express 5, React 19, Vite, TypeScript, pdfjs-dist, JSZip, headless LibreOffice conversion, DeepSeek V4.1 Flash.

## Development Process

### Step one: write the documentation before the code

This project differed from others: two definitive documents were written before any code—one stating what to build, one stating to what standard.

The most useful was the list of things explicitly not to build. It named nine exclusions, each with a reason. Once the boundary was written down, the first reaction to a new idea became "is this in scope?" rather than "this seems useful, let us add it".

### Step two: the parsing layer

Four input formats, three parsing paths: PDF through pdfjs to extract the text layer; Word and PowerPoint through JSZip to read the OOXML directly; plain text read as-is.

Track detection then examines the extracted text for the characteristics of a robotics event—field dimensions, task scores—or of a programming event—problem numbers, test points.

### Step three: validation from strict to graded

The initial self-check was strict: the number of rows had to match, task names had to be covered, and the paragraph structure had to follow the template. It then failed completely on an unfamiliar event.

### Step four: the export layer

Word is comparatively simple, though tables, sectioned headers, and page-number fields all have to be written by hand. The real difficulty is PDF—converting through an office suite in headless mode, where both the font problem and the partial-file problem arise.

## Key Difficulties and Solutions

### 1. Clause numbers come in four forms

The first implementation handled only the most common form, `§4.3`, with a regular expression. The test corpus used English-system rulebooks and passed. A Chinese-native rulebook, however, cites throughout as `§五（一）`—Chinese numerals and full-width parentheses—and nothing matched.

Two further forms then appeared: `R01` and `T12`, and the purely numeric `3.2.2`.

All four must be supported without false positives. Rulebooks are full of numbers: `6±0.2cm` is a tolerance, not a clause number, and "2 × 30 beams" is a part count, not a citation. The final approach adds a context constraint to numeric citations—they are accepted only near words such as "in accordance with", "pursuant to", or "see".

### 2. Three kinds of trap in time limits

Time limits are more insidious than clause numbers, because an error does not raise an exception—it merely produces an unreasonable schedule in the plan.

```typescript
export function extractTimeLimit(text: string): number {
  /**
   * Context anchor plus duration expression.
   * The duration pattern must prefer the compound form (X min Y sec), otherwise it
   * matches the trailing seconds first.
   */
  const DURATION = '(?:(\\d{1,3})\\s*分\\s*(\\d{1,2})\\s*秒|(\\d{1,3})\\s*分(?!\\s*\\d)|(\\d{2,3})\\s*秒)';

  const toSeconds = (m: RegExpExecArray): number => {
    const [, min1, sec1, minOnly, secOnly] = m;
    if (min1) return Number(min1) * 60 + Number(sec1); // "4 min 40 sec"
    if (minOnly) return Number(minOnly) * 60;          // "2 minutes"
    return Number(secOnly);                            // "150 seconds"
  };
```

**Compound expressions.** "4 min 40 sec" is neither 4 minutes nor 40 seconds; it is 280 seconds. The earlier regular expression matched "40 sec" first and computed the total as 40. The compound form must therefore be matched first.

**Staged sums.** Some events divide a single round into several stages:

```typescript
  /**
   * Staged sums: some events divide a round into several stages, and the rulebook reads
   * "each match is divided into an autonomous stage of 45 seconds and a manual stage of
   * 120 seconds", so a round is 45 + 120 = 165 seconds.
   * Taking only the first "45 seconds" budgets the time window at 35 seconds.
   */
  const stageRe =
    /(?:比赛时间|竞赛时间|总时间|总用时|总计用时|单轮时间)[^。；\n]{0,20}(?:分为|分成|包括|包含)[^。；\n]{0,120}/;
```

This also excludes the words for rest, debugging, preparation, and penalties—these are not competition stages, and including them inflates the total.

**Unit conversion.** Some rules use minutes and others seconds; comparing them directly produces absurd conclusions.

There is also a class of contradiction: the rulebook contradicts itself. In that case the model's reading of the full text takes precedence, and the regular expression serves only as a cross-check on individual matches:

```typescript
/**
 * The original text and the parsed card are read together: the model may write
 * "4 min 40 sec" as 40 when the source says 280—when they conflict, the card wins.
 */
export function resolveTimeLimit(...)
```

### 3. Arithmetic must not be delegated to the model

When generating a plan, certain numbers must not be left to the model: the total time window, task priority numbers, and several passages that must appear verbatim.

A reverse flow was therefore designed: the model handles content and judgement, but anything computed or required verbatim is overwritten by the server after generation. This is not "ask the model to get it right" but "whatever the model writes will be replaced".

The decision rests on a practical observation: a model's reliability on arithmetic is far below its reliability on semantic understanding. Asking it which stage a task belongs to works well; asking it to add three stage durations frequently produces an error.

### 4. Validators produce false positives

This was the most important lesson of the project.

The reason is simple: how to divide the tasks is decided by the model after reading the rules. For the built-in events the division is known, so a row-count equality can be hard-coded; for an unfamiliar event the model divides differently from expectation, the validator rejects it as unacceptable—and the output was in fact usable.

A missed detection costs "not good enough"; a false positive costs "a valid result is blocked and the user gets nothing". The latter is far more serious, because it destroys trust in the entire system.

The final approach is graded:

```typescript
export function validatePlan(...): Issue[]
// Issues have two levels: error blocks generation, warn only appears in the report
```

Known events receive hard constraints; unfamiliar events receive warnings only.

### 5. Two silent failures in export

**Fonts.** The converted Chinese text appeared as boxes, because headless mode does not read the system font configuration. The fix keeps the font configuration inside the project directory and points to it with an environment variable, so it applies only to the conversion process and does not pollute the system. A self-check at startup generates a test document, converts it to PDF, and reads back the embedded font list; if any font is missing, the service refuses to start.

**Partial files.** A conversion that fails midway leaves an incomplete PDF behind. If that file is then served from cache, every subsequent export returns the broken file—and it looks like a successful conversion.

```typescript
// Output verification: only a complete PDF is accepted; anything else is discarded and reconverted
const head = buf.subarray(0, 5).toString('latin1');   // '%PDF-'
const tail = buf.subarray(-1024).toString('latin1');  // must contain '%%EOF'
```

Both problems share one characteristic: the failure is silent. Boxes look like "the font is not installed"; a broken PDF looks like "it has already been converted". Without a check at the exit, the user receives something broken.

## Testing and Deployment

Verification runs at four levels:

| Level | Content | Result |
|---|---|---|
| Development self-check | Upload, parse, generate, export, failure states | 19 items |
| Dual-track recognition regression | 9 real rulebooks and 33 past exam problems | 42/42 |
| External rulebook end-to-end | World Robot Contest, MakeX, VEX, CSP and others | 8/8 |
| Module-level self-check | Time limits, budgets, clause numbers, tracks, divisions | 26/26 |

{{< figure src="/images/saiyi/04-acceptance.webp" caption="Acceptance checklist: each item executed, all passing" >}}

Deployment is a local service: run `NODE_ENV=production npx tsx server/index.ts` (or use the bundled launcher script), and open `127.0.0.1:8787`.

LibreOffice is required for conversion, so the environment is checked at startup: fonts, converter, and compiler are all mandatory, and the service exits on failure rather than reporting an error only when an export is attempted.

## Conclusion

One class of input is explicitly unsupported: creative-work review competitions. They have no field and no task scores, so three fields of the rule card cannot be filled in at all. The system states that the input is unsupported rather than generating something that looks complete but is in fact hollow.

Planned work: coverage comparison against golden samples, automatic classification of unfamiliar events, and turning the coach's review comments into a feedback loop that can be filled back in.
