---
title: "一棵由光点构成的树：圣诞树 App 开发记录"
date: "2026-12-18T00:10:00+08:00"
draft: false
summary: "十二月的每一天亮一盏灯，圣诞当天粒子重组为一句祝福。用 Metal 从零写一棵会自己长大的树——参数化生成、弹簧物理、非谐分音，还有被裁了三次的树底。"
ShowToc: true
---

## 核心功能与演示

- 日期驱动的状态机：12/1 前余烬微光 → 每日多亮一盏 → 圣诞当天全亮 + 粒子成字 → 之后定格
- 手势交互：旋转、缩放、吹散、长按爆发
- 程序合成的音乐盒，三首曲子无缝循环
- 桌面小组件（小号，纯日期计算）
- 通知提醒
- 无障碍：VoiceOver 合成朗读、减弱动态效果适配

{{< figure src="/images/xmas/01-default.webp" caption="默认形态：距圣诞 6 天，已点亮 18 盏" >}}

{{< figure src="/images/xmas/02-christmas.webp" caption="圣诞当天：粒子重组为 Merry Christmas" >}}

{{< figure src="/images/xmas/03-settings.webp" caption="设置面板：音乐开关、通知开关、重看动画" >}}

## 技术架构

```
XmasTree/
├── Metal/
│   ├── TreeConfig.swift        所有可调参数的唯一真源
│   ├── ParticleSystem.swift    粒子生成与状态（SoA buffer）
│   ├── Shaders.metal           1 个 compute kernel + 3 条渲染管线
│   ├── TreeRenderer.swift      MTKView 协调
│   └── ParticleTreeView.swift
├── Logic/
│   ├── DateState.swift         日期 → 阶段/点亮数（纯函数）
│   ├── CountdownTimer.swift
│   └── GlyphSampler.swift      文字采样成粒子目标点
├── Audio/
│   ├── MusicBoxSynth.swift     AVAudioSourceNode 实时合成
│   └── MIDICatalog.swift       曲目数据
├── UI/                         叠层、设置、调试面板
└── Notifications/
```

技术栈：SwiftUI · Metal（compute + render）· AVAudioEngine / AVAudioSourceNode · WidgetKit · 最低 iOS 18。

数据流很单一：`DateState`（纯函数）决定点亮几盏、树整体亮度；渲染层只读结果，不做日期判断。所有时间相关的逻辑收在一个地方，这样「现在几点、该是什么状态」永远只有一个答案。

## 开发过程（复盘式）

### 第一步：先写 34 页产品文档

动手之前先写了一份产品文档，包含五条设计原则、完整视觉规范、状态矩阵、无障碍要求和六个里程碑。

最有用的是那五条设计原则加一条裁决规则：「有争议时，按编号顺序取先满足的一条」。它让后面每一个取舍都有依据，而不是凭感觉。

比如「安静优先于热闹」直接决定了不加音效弹窗；「一棵树，一句倒计时，而已」决定了不显示任何多余界面元素。

### 第二步：样机先行

真实开发之前先做了一个 HTML 样机，专门用来调树的形态。

树好不好看，参数调起来很快——但编译一次要几十秒。样机让我能在一个浏览器窗口里反复改参数看效果。参数定稿之后再同步进 Swift 工程。

{{< figure src="/images/xmas/04-prototype.webp" caption="HTML 样机：调树形参数用的对照窗口" >}}

### 第三步：先把帧率打满，再谈好看

M1 的目标不是「树能看」，是「两万粒子 60fps」。

先保证性能，再往上加东西。后面加树干、底座、描边时，每次都回头看帧率有没有掉——给它们设了粒子预算，实测 4 倍 CPU 降频下仍保持 60fps。

### 第四步：三轮视觉复核

树的形态经过三轮复核，每轮都是「截图 → 指出问题 → 改参数 → 再截图」。

被指出最多的问题除了树底被裁，还有灯串太粗（像金色管道而不是细光点）、树顶尖段太空（星和第一层枝条之间断开）。后两个都是靠调参解决的：灯串的粗细从 0.014 降到 0.008，树尖加了一簇顶梢粒子。

{{< figure src="/images/xmas/05-compare.webp" caption="第一版与第三版的对比：灯串变细、树尖补齐、树底完整" >}}

## 关键难点与解决

### 一、树是算出来的

整棵树没有用任何模型文件或贴图，全部由参数生成。

结构是分层的：七层枝条，每层八根主枝，主枝上再挂两根二级枝；枝干从下往上逐渐收窄，每层相对上一层旋转一个固定角度。灯串是两条独立的空间螺旋。

```swift
// TreeConfig：所有可调参数的唯一真源
static let height: Float = 4.0
static let radiusBottom: Float = 1.68
static let radiusTop: Float = 0.12
static let branchLayers: Int = 7
static let branchCountPerLayer: Int = 8
static let branchTwist: Float = 0.55
static let branchDroop: Float = 0.62
static let garlandShare: Float = 0.24
```

这个选择有很实际的理由：用粒子构成的树本来就该是生成出来的，用外部资产反而别扭；更重要的是，程序化生成意味着没有素材署名问题，包体也小。

### 二、上万颗粒子怎么动

树上每一颗粒子都在往目标位置靠，用的是弹簧模型：一个往目标拉的力，加一个和速度成正比的阻尼。

好处是任何外力扰动之后它会自己回到原位，不需要额外动画。所以「吹散」这个交互几乎没写代码——给粒子一个随机初速度，剩下的交给弹簧。

```metal
kernel void spring_update(device float4 *pos [[buffer(0)]],
                          device float4 *vel [[buffer(1)]],
                          device const float4 *home [[buffer(2)]],
                          device const float4 *attr [[buffer(3)]],
                          constant SpringParams &p [[buffer(4)]],
                          uint id [[thread_position_in_grid]])
{
    float4 p4 = pos[id];
    float4 v4 = vel[id];
    float3 h = home[id].xyz;
    float3 x = p4.xyz;

    float seed = attr[id].x;
    float j = 1.0 + (seed - 0.5) * 2.0 * p.jitter;     // 0.85 … 1.15
    float frames = clamp(p.dt * 60.0, 0.0, 4.0);        // 防后台回前台爆炸

    float kk = 1.0 - pow(max(1.0 - p.stiffness * j, 0.0), frames);
    float dd = pow(p.damping, frames * (2.0 - j));

    // 成字「自下而上」错峰：attr.z 是这颗粒子的起飞延迟
    float gate = 1.0;
    if (p.revealStart >= 0.0) {
        float delay = attr[id].z;
        float t = clamp((p.now - p.revealStart - delay) / 0.45, 0.0, 1.0);
        gate = t * t * (3.0 - 2.0 * t);
    }

    float3 v = v4.xyz * dd + (h - x) * kk * gate;
    x += v;

    pos[id] = float4(x, p4.w);
    vel[id] = float4(v, 0.0);
}
```

三处值得说：

**帧率无关。** 弹簧系数按 60fps 每帧调，但实际帧间隔不固定。所以把系数换算成连续域的指数量，按实际帧数推进。`frames` 的钳制上限是必须的——App 从后台切回来时两帧可能隔几分钟，不钳制的话一帧推进会算出巨大位移，整棵树炸开成一团。

**个体偏差。** 每颗粒子按随机种子给刚度和阻尼 ±15% 偏差，否则所有粒子同时归位，看起来像整块布在抖。

**数据布局。** 位置、速度、目标、颜色各一个缓冲区，而不是每颗粒子存一个结构体。在 GPU 上，问「所有粒子的 x 坐标」比问「第 n 个粒子的全部信息」更常见。

### 三、成字

用系统字体把 Merry Christmas 渲染到离屏画布上，逐像素扫描，把不透明的点采出来当目标位置。

第一个版本的问题是采样点太少，字看起来是碎的。因为粒子数量固定，字号越大、笔画越粗，每个粒子平均覆盖的面积就越大。最后的做法是允许重复采样——同一位置可以分到多颗粒子，靠叠加变亮，而不是靠数量把字填满。

字的回落不需要额外动画：把目标位置改回树上的位置，弹簧会自然把它们带回去。

### 四、音乐盒为什么听起来像电子琴

第一版用的是整数倍泛音——基频、二倍、四倍。听起来像电子琴，不像音乐盒。查了才知道，真实簧片振动是非谐的：各次分音的比例不是整数关系，而且高次分音衰减更快。

```swift
// ── 音乐盒音色：按「自由-夹持金属条」的弯曲振动模态建模 ──
//
// 真实的音乐盒/钢片琴发声体是一端固定的金属簧片，其弯曲振动
// 分音**不是整数倍**，而是非谐序列：
//     f1 : f2 : f3 : f4 ≈ 1 : 6.27 : 17.55 : 34.39（自由-自由梁）
//     实际音乐盒因齿根夹持，听感上接近 1 : 2.76 : 5.40 : 8.93
//
// 正是这个非整数比例带来金属「叮」的质地；用整数倍会听起来像
// 电子琴或八音盒玩具。
//
// 高次分音衰减更快（真实簧片里高模阻尼大），所以 decay 逐级递减。
appendPartial(f,        gain * 1.000, decay: 1.00, into: &voices)
appendPartial(f * 2.76, gain * 0.140, decay: 0.48, into: &voices)
appendPartial(f * 5.40, gain * 0.045, decay: 0.30, into: &voices)
appendPartial(f * 8.93, gain * 0.018, decay: 0.20, into: &voices)
```

音色之外还有一个细节：曲子之间无缝衔接。原来是每首结束停两秒再接下一首，后来觉得那两秒空白很出戏，改成直接接上。

### 五、同一个 bug 修了三次

树的底部一直在被裁。

第一次和第二次都是调参数：把取景的下边界往上挪一点。挪完就正常了，但换个机型或换一版样机，又裁了。

第三次我停下来，去看那个边界值是怎么来的。发现它是个估算——按树的最底层枝条位置减一个固定值。但枝条在末端会下垂，实际最低点比树干底部还要低。估算值偏高，所以树底一直被切掉一点。

修法是按枝条的参数公式解析地算出真实最低点，而不是估一个值。同时把取景逻辑从「按屏幕总高算」改成「按扣掉上下界面之后的可用区算」——原来的算法里，底部界面高度从来没参与过计算。

```swift
// 取景参数口径（竖屏，iPhone 852pt 高）：
// topUiHeight 165 / bottomUiHeight 112 / topFrac 0.03 / bottomFrac 0.97
// 树从屏幕约 19% 处到约 87% 处，最下圈枝条完整，树尖接到星。
```

这件事之后我给自己留了一句话：同一个 bug 修三次还没好，说明修的位置错了。

## 验证与分发

没有云端部署，验证主要在本地：

- **帧率**：三档粒子量（8k / 16k / 30k）在目标机上稳定 60fps；新增的树干、底座、描边在 4 倍 CPU 降频下仍保持 60fps
- **阶段验证**：调试时用启动参数强制进入某个阶段，不用改系统日期

```bash
xcrun simctl launch ... -phase waiting|lightingN|christmas|afterglow
```

- **视觉复核**：三轮截图比对，每轮记录问题与处理
- **无障碍**：VoiceOver 朗读随日期变化；开启「减弱动态效果」时关闭自动旋转、飘雪、呼吸

分发是个人自用，不走 App Store。真机安装要在 Xcode 里登录签名账号——这一步目前还没做，是本项目唯一悬着的事。

## 总结与未来规划

这是一个只做一年的项目，2026 年用完就结束。现在做到真机调优阶段。

从技术上看，它让我第一次完整走通了 GPU 粒子系统的全部环节：参数化生成、compute 物理、渲染管线、实时音频合成。这些经验后面能直接用在别的地方。

从产品上看，最大的收获是那份设计原则——它证明了「先想清楚不要什么」比「先想要什么」更能约束一个项目。

---
