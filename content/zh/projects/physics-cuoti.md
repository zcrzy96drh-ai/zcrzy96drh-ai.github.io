---
title: "每周两个小时的活：把错题整理交给工具"
date: "2026-09-23"
draft: false
summary: "一份试卷进去，两份排版好的错题文档出来。真正的难点不是写文档，是定位——不逐页看图，怎么知道那道题的图在哪。"
ShowToc: true
---

## 核心功能与演示

- 支持 PDF / Word / 拍照扫描件三类输入，扫描件自动走 OCR
- 自动识别题号、按题型排序（选择 → 填空 → 计算 → 大题）
- 插图自动裁剪、表格保留、选项自动排版
- 输出两份文档：纯题目、解析
- 支持初中任意学科

{{< figure src="/images/cuoti/01-output.png" caption="产出：桌面上的两份文档，一份纯题目、一份解析" align="center" >}}

{{< figure src="/images/cuoti/02-contact.png" caption="总览图：一次核对全部裁剪结果" align="center" >}}

## 技术架构

单脚本，八个子命令：

```
prep     PDF WORKDIR     周数 + 页面 PNG + 文字层/OCR + 题目索引 + 行坐标
grid     IMG OUT         给页面加坐标网格（辅助目测）
crop     PDF --batch     批量裁图（避文字 + 墨迹收缩 + 空图检测）
contact  OUT IMG...      多张图拼一张总览（一次读图核对）
readgraph IMG            坐标图读数（轴检测 / 标定 / 探针）
init     JSON            新建 NDJSON
add      JSON            追加一道题
build    JSON            生成两份 docx + 自检
```

技术栈：Python · PyMuPDF（解析与渲染）· tesseract OCR · numpy / Pillow（墨迹检测）· python-docx（文档生成）· uv（隔离环境）。

## 开发过程（复盘式）

### 第一步：先做能看见的部分

第一版只做了「生成文档」——给一份已经手工整理好的题目列表，输出两份 Word。

这一步很快，因为不需要处理图片和 OCR。做完之后立刻发现：真正花时间的不是排版，是找题和裁图。所以后面的精力全部投在了定位上。

### 第二步：把「读图」当成稀缺资源

整个工具的架构其实是围绕「怎么少读图」设计的。

先建坐标索引，再用索引推断图的位置，再用总览图一次核对——每一步都是在减少读图次数。这个思路后来被写成了明确的预算规则。

### 第三步：交给真实试卷检验

内置测试用例都是干净的 PDF，文字层完整。真实试卷不一样：有的是扫描件没有文字层；有的拍歪了行是斜的；有的题目跨页。

这些情况逼出了好几个修正：扫描件自动走 OCR、行坐标加容差、跨页题取两页的坐标范围。

## 关键难点与解决

### 一、先解决定位

做这个工具最大的障碍不是生成文档，是知道内容在哪。

一页试卷扫描图，要裁出第 7 题的配图，得先知道第 7 题在哪一行、它的图在文字上面还是下面。最直觉的做法是一页一页看图，但那太贵了——看一张整页图的开销，够看十来张局部小图。

所以第一步是建索引。抽出文字层之后，按题号行的位置切分：

```python
def _qindex(pages_lines):
    """pages_lines: {page: [行dict]}，坐标须已换算到150dpi像素"""
    qs = []
    for page, lines in pages_lines.items():
        for i, d in enumerate(lines):
            t = d["t"]
            m = QNUM_RE.match(t)
            if not m:
                continue
            num = m.group(1).replace(" ", "")
            if not (1 <= int(num) <= 60) or not (_has_cjk(t) or len(t) >= 10):
                continue  # 护栏：防纯数字行/表格行误判
            nxt = next((l["y0"] for l in lines[i + 1:] if QNUM_RE.match(l["t"])), None)
            qs.append({"num": num, "page": page, "y0": round(d["y0"]),
                       "y1": round(nxt if nxt else d["y1"] + 400),
                       "snippet": t[:24]})
    return qs
```

题号的正则要能容忍 OCR 的误识：

```python
QNUM_RE = re.compile(
    # 题号行：1. 1、 1， 1（ 1( 1[ 及「1␣正文」；容忍OCR空格/标点误识
    r"^\s*(\d(?:\s?\d)?)(?:\s*[.、．,，:：;；](?!\d)|\s*[（(\[【]|\s+(?=\S))")
```

有了索引，大部分图不用看也能定位：题干写「如图所示」，图通常就夹在这道题的题干行和下一行之间。按这个空档给一个粗框，再让裁剪工具自动收边。

### 二、自动收边做两件事

**避文字。** 把框的上边界压到题干行以下、下边界压到选项行以上：

```python
def _snap_lines(it, lines):
    """利用行坐标把粗框顶/底压到题干/选项行之外（只处理从框左缘以左开始的行，
    即题干/选项行；图内标注不从左缘开始，不受影响）"""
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

**找墨迹。** 在框内统计非白像素的分布，把边界收到真正有内容的地方，顺带检测空图：

```python
INK_TH, INK_MIN_RATIO = 180, 0.0005    # 墨迹阈值 / 空图判定

def _ink_bbox(img):
    gray = img.convert("L")
    hist = gray.histogram()
    ratio = sum(hist[:INK_TH]) / (img.width * img.height)
    bbox = gray.point(lambda p: 255 if p < INK_TH else 0).getbbox()
    return bbox, ratio
```

如果框里什么都没有，直接报错，而不是生成一张空白图片混进文档。

### 三、坐标图不能猜

有一类题特别麻烦：题干给了坐标图，让你读某个点的数值或两线交点。

在缩略图上猜是不行的——差一格刻度就是完全不同的答案。所以做了一个读数工具：先检测轴线，用两个已知刻度标定像素和数值的对应关系，然后在指定列上扫描，找出曲线的像素位置。

```bash
# 点名 token，并把常见全角标点与「|」纳入 token 边界
cuoti.py crop "$PDF" --page 2 --x0 .. --y0 .. --x1 .. --y1 .. --out figs/g.png --dpi 600 --no-auto
# 输出过滤兜底：模型名脱敏（提示词规则的系统侧保障，拦截→替换为"该成员"）
cuoti.py readgraph figs/g.png --axes
# 显示名白名单：主持人 @点名 是合法称呼，不脱敏（否则调派点名失效）
cuoti.py readgraph figs/g.png --xcal 50=0,760=3 --ycal 540=0,80=3 --probx 760,400
```

标定这个设计是必要的，因为同一张图裁下来的尺寸可能不一样，直接按像素算会错。

曲线压着虚线或多线交叉时，工具会给出多个像素簇，结合图例与物理意义人工判定——这部分不打算全自动，因为图本身的歧义不是算法能解决的。

### 四、上下文容量

写题目内容时有个很实际的问题：一次处理二十道题，如果每道题都往上下文里塞一次完整内容，很快就满了。

所以改成逐条追加：先建一个文件，然后一道题一条命令，内容直接落盘。

```bash
cuoti.py init "$WORK/questions.ndjson" --week 6 --out-dir ~/Desktop
cuoti.py add "$WORK/questions.ndjson" '{"src":"7","type":"选择","stem":"…","answer":"B",...}'
```

这个改动看起来小，但它决定了工具能不能处理长试卷——不是性能问题，是上下文容量的问题。

### 五、预算：防失控

工具里写了一条现在看有点奇怪的规则：读图不超过八次。

不是技术上做不到更多，而是要有意识地防失控。整理一份试卷正常应该读几次图：一张总览图、两三张预览、再加几张局部确认。如果需要反复打开大图去核对，说明前面的定位做错了，应该回去修定位，而不是继续硬扛。

同样的思路还有两条：外部调用次数上限、返工轮次上限。返工超过一轮还不过，就先停下来跟用户说明情况，而不是无限重试。

### 六、表格里的文字

OCR 对表格线框内的文字识别率很差，经常整块漏掉或者串行。

这类内容不能依赖 OCR，得裁一张高分辨率的局部图，人工读数。

{{< figure src="/images/cuoti/03-table.png" caption="表格题：高分辨率局部裁剪，人工确认数字" align="center" >}}

## 测试与部署

自检在生成阶段自动执行：题数、图数、答案泄漏、完整性四项，任何一项不过就拒绝生成。

```bash
cuoti.py build "$WORK/questions.ndjson" --render
```

`--render` 会用内置渲染器出页面预览图，检查版式：标题居中、编号连续、表格有边框、图清晰。这个预览不依赖 LibreOffice 和系统字体，所以在任何机器上都能跑。

部署就是把这个目录装进技能目录：

```
~/.claude/skills/physics-cuoti/
├── SKILL.md          技能说明（触发条件 + 流程 + 预算）
├── scripts/cuoti.py  全部实现
└── assets/           示例数据
```

依赖通过 PEP 723 内联声明，uv 第一次运行自动建隔离环境，不需要手动 `pip install`。

## 总结与未来规划

现在每周的实际用时从两三个小时降到十几分钟，大部分时间花在自己解题上——这部分不打算交出去，因为判断一道题为什么错，本来就是老师的工作。

后续想做的事：把「为什么错」也做成结构化标签（概念不清 / 计算失误 / 审题偏差），这样长期积累下来能看出趋势；以及把多份周错题合并成一本学期总册。
