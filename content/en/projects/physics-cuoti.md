---
title: "Two Hours a Week: Handing Error-Question Collation to a Tool"
date: "2026-09-23"
draft: false
summary: "One exam paper goes in; two formatted error-question documents come out. The real difficulty is not writing the documents but locating content—working out where a question's diagram is without viewing every page."
ShowToc: true
---

## Core Features

- Accepts PDF, Word, and photographed scans; scans are handled by OCR automatically
- Detects question numbers and sorts by question type (multiple choice, fill-in-the-blank, calculation, extended response)
- Automatic diagram cropping, table preservation, and option layout
- Produces two documents: questions only, and solutions
- Works for any subject at lower-secondary level

{{< figure src="/images/cuoti/01-output.webp" caption="Output: two documents on the desktop, one with questions only and one with solutions" >}}

{{< figure src="/images/cuoti/02-contact.webp" caption="Contact sheet: all crops checked in a single view" >}}

## Architecture

A single script with eight subcommands:

```
prep      PDF WORKDIR     Week number, page images, text layer or OCR, question index, line coordinates
grid      IMG OUT         Overlay a coordinate grid on a page (for visual estimation)
crop      PDF --batch     Batch cropping (line avoidance, ink shrink, blank detection)
contact   OUT IMG...      Composite several images into one contact sheet for a single review
readgraph IMG             Graph reading (axis detection, calibration, probing)
init      JSON            Create the NDJSON file
add       JSON            Append one question
build     JSON            Generate both docx files and self-check
```

Stack: Python, PyMuPDF (parsing and rendering), tesseract OCR, numpy and Pillow (ink detection), python-docx (document generation), uv (isolated environment).

## Development Process

### Step one: build the part that is visible

The first version only handled document generation—given a list of questions that had already been collated by hand, it produced two Word files.

That step was quick because it involved no images and no OCR. It immediately showed that the time-consuming part was not layout but finding the questions and cropping the diagrams. All subsequent effort therefore went into locating content.

### Step two: treat image reading as a scarce resource

The architecture of the tool is in fact built around reading as few images as possible.

Build a coordinate index, use the index to infer where a diagram is, then verify everything at once on a contact sheet—each step reduces the number of images read. That approach was later written down as an explicit budget rule.

### Step three: test against real exam papers

The built-in test cases were all clean PDFs with complete text layers. Real papers differ: some are scans with no text layer at all; some are photographed at an angle so the lines are skewed; some questions span two pages.

These cases forced several corrections: scans route automatically to OCR, line coordinates carry a tolerance, and questions that span pages take their coordinate range from both pages.

## Key Difficulties and Solutions

### 1. Solve location first

The largest obstacle is not generating the document but knowing where the content is.

To crop the diagram for question 7 from a scanned page, the system must first know which line question 7 begins on and whether its diagram is above or below the text. The obvious approach is to look at each page, but that is expensive—reading one full page costs as much as reading a dozen small crops.

The first step is therefore to build an index. Once the text layer is extracted, it is divided at the positions of question-number lines:

```python
def _qindex(pages_lines):
    """pages_lines: {page: [line dict]}; coordinates must already be in 150 dpi pixels"""
    qs = []
    for page, lines in pages_lines.items():
        for i, d in enumerate(lines):
            t = d["t"]
            m = QNUM_RE.match(t)
            if not m:
                continue
            num = m.group(1).replace(" ", "")
            if not (1 <= int(num) <= 60) or not (_has_cjk(t) or len(t) >= 10):
                continue  # Guard: avoid treating numeric-only lines or table rows as questions
            nxt = next((l["y0"] for l in lines[i + 1:] if QNUM_RE.match(l["t"])), None)
            qs.append({"num": num, "page": page, "y0": round(d["y0"]),
                       "y1": round(nxt if nxt else d["y1"] + 400),
                       "snippet": t[:24]})
    return qs
```

The question-number pattern must tolerate OCR misrecognition:

```python
QNUM_RE = re.compile(
    # Question-number lines: 1. 1、 1， 1（ 1( 1[ and "1  text"; tolerates OCR spacing and punctuation errors
    r"^\s*(\d(?:\s?\d)?)(?:\s*[.、．,，:：;；](?!\d)|\s*[（(\[【]|\s+(?=\S))")
```

With the index, most diagrams can be located without viewing anything: when the question says "as shown in the figure", the figure usually sits between the question's text line and the following line. A rough box is drawn over that gap, and the cropping tool then tightens it automatically.

### 2. Automatic tightening does two things

**Avoid text.** The top edge is pushed below the question line and the bottom edge above the option lines:

```python
def _snap_lines(it, lines):
    """Use line coordinates to push the rough box's top and bottom outside the question
    and option lines. Only lines starting at or left of the box's left edge are considered,
    i.e. question and option lines; labels inside a figure do not start at the left edge
    and are unaffected."""
    x0, y0, x1, y1 = it["x0"], it["y0"], it["x1"], it["y1"]
    h = y1 - y0
    cand = [l for l in lines if l["x0"] <= x0 + 10 and l["x1"] > x0 and l["x0"] < x1]
    tops = [l for l in cand if l["y0"] < y0 + 0.30 * h and y0 - 4 < l["y1"] < y0 + 0.5 * h]
    bots = [l for l in cand if l["y1"] > y1 - 0.30 * h and y1 - 0.5 * h < l["y0"] < y1 + 4]
    nx = [x0, y0, x1, y1]
    if tops:
        nx[1] = max(l["y1"] for l in tops) + 3
    if bots:
        nx[3] = min(l["y0"] for l in bots) - 3
    if nx[3] - nx[1] >= 40 and nx != [x0, y0, x1, y1]:
        return {**it, "y0": nx[1], "y1": nx[3]}, {"from": [x0, y0, x1, y1], "to": nx}
    return it, None
```

**Find the ink.** The distribution of non-white pixels within the box is measured, the boundary is tightened to where content actually exists, and blank images are detected along the way:

```python
INK_TH, INK_MIN_RATIO = 180, 0.0005    # Ink threshold and blank-image criterion

def _ink_bbox(img):
    gray = img.convert("L")
    hist = gray.histogram()
    ratio = sum(hist[:INK_TH]) / (img.width * img.height)
    bbox = gray.point(lambda p: 255 if p < INK_TH else 0).getbbox()
    return bbox, ratio
```

If a box contains nothing, the tool raises an error rather than producing a blank image that slips into the document.

### 3. Graphs cannot be guessed

One class of question is especially awkward: the stem provides a graph and asks for the value at a particular point or at the intersection of two lines.

Guessing from a thumbnail is unacceptable—one grid division can change the answer entirely. A reading tool was therefore built: detect the axes, calibrate the pixel-to-value mapping using two known ticks, then scan a specified column to find where the curve lies.

```bash
# 1. Crop the region at high dpi
cuoti.py crop "$PDF" --page 2 --x0 .. --y0 .. --x1 .. --y1 .. --out figs/g.png --dpi 600 --no-auto
# 2. Detect axis and grid-line pixel positions
cuoti.py readgraph figs/g.png --axes
# 3. After calibration, probe: x=50↔0, x=760↔3; y=540↔0, y=80↔3
cuoti.py readgraph figs/g.png --xcal 50=0,760=3 --ycal 540=0,80=3 --probx 760,400
```

Calibration is necessary because the same graph cropped at different sizes would otherwise give different pixel-based readings.

When a curve overlaps a dashed line or several lines cross, the tool returns multiple pixel clusters, and the choice is made by hand using the legend and the physical meaning—this part is deliberately not fully automated, because ambiguity in the figure itself is not something an algorithm can resolve.

### 4. Context capacity

There is a practical problem when writing question content: processing twenty questions in one pass means pushing the full content of each question into the context, which fills up quickly.

The approach was changed to incremental appends: create the file once, then one command per question, with content written straight to disk.

```bash
cuoti.py init "$WORK/questions.ndjson" --week 6 --out-dir ~/Desktop
cuoti.py add "$WORK/questions.ndjson" '{"src":"7","type":"choice","stem":"…","answer":"B",...}'
```

The change looks minor, but it determines whether the tool can handle a long paper at all—not a performance issue, a context-capacity one.

### 5. Budgets as a guard against loss of control

The tool contains a rule that now looks somewhat strange: no more than eight image reads.

Not because more is technically impossible, but as a deliberate guard against loss of control. Collating a paper normally requires a handful of reads: one contact sheet, two or three previews, and a few local confirmations. If large images have to be reopened repeatedly to check something, the earlier location work was wrong and should be fixed—rather than continuing to push through.

Two further rules follow the same reasoning: an upper bound on external calls, and an upper bound on rework rounds. If a second attempt still fails, the tool stops and explains the situation rather than retrying indefinitely.

### 6. Text inside tables

OCR performs poorly on text enclosed by table borders; whole blocks are frequently missed or run together across rows.

Such content cannot rely on OCR. A high-resolution local crop is taken and the figures are read by hand.

{{< figure src="/images/cuoti/03-table.webp" caption="A table question: high-resolution local crop, figures confirmed by hand" >}}

## Testing and Deployment

Self-checks run automatically during generation: question count, figure count, answer leakage, and completeness. If any one fails, generation is refused.

```bash
cuoti.py build "$WORK/questions.ndjson" --render
```

`--render` produces page previews with a built-in renderer so the layout can be checked: centred title, continuous numbering, bordered tables, clear figures. The preview does not depend on LibreOffice or system fonts, so it runs on any machine.

Deployment means installing the directory as a skill:

```
~/.claude/skills/physics-cuoti/
├── SKILL.md          Skill description (trigger conditions, workflow, budgets)
├── scripts/cuoti.py  The entire implementation
└── assets/           Sample data
```

Dependencies are declared inline through PEP 723, and uv creates an isolated environment on first run; no manual `pip install` is needed.

## Conclusion

Actual weekly effort has fallen from two or three hours to around fifteen minutes, most of which is spent solving the questions myself—that part is deliberately not delegated, since determining why a question was answered incorrectly is properly the teacher's work.

Planned work: turning "why it was wrong" into structured tags (misunderstood concept, arithmetic slip, misread the question) so that patterns emerge over time, and merging the weekly documents into a single semester volume.
