---
title: "A Tree Made of Light: Building the Christmas Tree App"
date: "2026-12-18T00:10:00+08:00"
draft: false
summary: "One light comes on for each day of December, and on Christmas Day the particles rearrange into a greeting. A tree that grows by itself, written from scratch in Metal—parametric generation, spring physics, inharmonic partials, and a tree base that had to be fixed three times."
ShowToc: true
---

## Core Features

- A date-driven state machine: ember glow before 1 December, one light added per day, full illumination with particle lettering on Christmas Day, then a still tableau afterwards
- Gesture interaction: rotation, zoom, dispersal, long-press burst
- A procedurally synthesised music box with three seamless tracks
- A small home-screen widget, computed purely from the date
- Notifications
- Accessibility: VoiceOver narration and adaptation for Reduce Motion

{{< figure src="/images/xmas/01-default.webp" caption="Default state: six days to Christmas, eighteen lights lit" >}}

{{< figure src="/images/xmas/02-christmas.webp" caption="Christmas Day: particles rearranged into Merry Christmas" >}}

{{< figure src="/images/xmas/03-settings.webp" caption="Settings: music, reminders, visual density" >}}

## Architecture

```
XmasTree/
├── Metal/
│   ├── TreeConfig.swift        Single source of truth for every tunable parameter
│   ├── ParticleSystem.swift    Particle generation and state (SoA buffers)
│   ├── Shaders.metal           One compute kernel plus three render pipelines
│   ├── TreeRenderer.swift      MTKView coordination
│   └── ParticleTreeView.swift
├── Logic/
│   ├── DateState.swift         Date -> phase and lit count (pure function)
│   ├── CountdownTimer.swift
│   └── GlyphSampler.swift      Samples text into particle target points
├── Audio/
│   ├── MusicBoxSynth.swift     Real-time synthesis through AVAudioSourceNode
│   └── MIDICatalog.swift       Track data
├── UI/                         Overlay, settings, debug panel
└── Notifications/
```

Stack: SwiftUI, Metal (compute and render), AVAudioEngine / AVAudioSourceNode, WidgetKit, minimum iOS 18.

The data flow is deliberately narrow: `DateState`, a pure function, decides how many lights are lit and the overall brightness of the tree; the rendering layer reads the result and makes no date decisions of its own. All time-dependent logic lives in one place, so the question "what time is it, and therefore what should the state be" always has exactly one answer.

## Development Process

### Step one: a thirty-four-page product document first

Before any code, a product document was written covering five design principles, a complete visual specification, a state matrix, accessibility requirements, and six milestones.

The most useful part was the five design principles plus a decision rule: where there is disagreement, take the first principle satisfied in numbered order. Every later trade-off then had a basis rather than an intuition.

For example, "quiet before festive" settled that there would be no sound effects or pop-ups, and "one tree, one countdown, nothing more" settled that no superfluous interface element would appear.

### Step two: prototype first

An HTML prototype was built before real development, purely to tune the shape of the tree.

Whether a tree looks right can be judged quickly, but a full build takes some tens of seconds. The prototype allowed parameters to be changed repeatedly in a browser window. Once the parameters were settled, they were ported into the Swift project.

{{< figure src="/images/xmas/04-prototype.webp" caption="HTML prototype: the comparison window used to tune the tree's shape" >}}

### Step three: hit the frame rate before worrying about looks

The goal of the first milestone was not that the tree looked good but that twenty thousand particles ran at 60 fps.

Performance first, features afterwards. When the trunk, base, and rim were added later, the frame rate was re-checked each time—each received a particle budget, and the result still held 60 fps at a 4× CPU slowdown.

### Step four: three rounds of visual review

The shape of the tree went through three rounds of review, each following the same pattern: screenshot, identify the problem, adjust parameters, screenshot again.

Beyond the recurrent cropping of the tree base, the most frequent findings were that the garland was too thick—a golden pipe rather than fine points of light—and that the top of the tree was too sparse, with a gap between the star and the first layer of branches. Both were resolved by parameter changes: the garland thickness went from 0.014 to 0.008, and a cluster of tip particles was added at the crown.

{{< figure src="/images/xmas/05-compare.webp" caption="Comparison of the first and third versions: thinner garland, filled crown, complete base" >}}

## Key Difficulties and Solutions

### 1. The tree is computed

The entire tree uses no model files and no textures; everything is generated from parameters.

The structure is layered: seven layers of branches, eight primary branches per layer, each carrying two secondary branches; the radius narrows towards the top, and each layer is rotated by a fixed angle relative to the one below. The garland is two independent spatial helices.

```swift
// TreeConfig: the single source of truth for every tunable parameter
static let height: Float = 4.0
static let radiusBottom: Float = 1.68
static let radiusTop: Float = 0.12
static let branchLayers: Int = 7
static let branchCountPerLayer: Int = 8
static let branchTwist: Float = 0.55
static let branchDroop: Float = 0.62
static let garlandShare: Float = 0.24
```

The choice is a practical one: a tree made of particles ought to be generated, and external assets would in fact feel wrong; more importantly, procedural generation means no asset licences and a small bundle.

### 2. How tens of thousands of particles move

Every particle is drawn towards its target position by a spring model: a force towards the target plus damping proportional to velocity.

The advantage is that after any external disturbance the particles return on their own, with no additional animation. The dispersal interaction therefore required almost no code—give each particle a random initial velocity and let the spring do the rest.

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
    float frames = clamp(p.dt * 60.0, 0.0, 4.0);        // guards against a huge step after backgrounding

    float kk = 1.0 - pow(max(1.0 - p.stiffness * j, 0.0), frames);
    float dd = pow(p.damping, frames * (2.0 - j));

    // Staggered take-off for the lettering: attr.z is this particle's delay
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

Three points are worth explaining.

**Frame-rate independence.** The spring coefficients were tuned per frame at 60 fps, but the actual frame interval varies. The coefficients are therefore converted to a continuous-domain exponential and advanced by the actual number of frames. Clamping `frames` is essential—when the app returns from the background, two frames may be minutes apart, and without the clamp a single step computes an enormous displacement and the whole tree explodes.

**Per-particle variation.** Each particle applies a ±15% deviation to stiffness and damping based on its random seed; without this every particle returns in lockstep and the tree looks like a single sheet of cloth twitching.

**Data layout.** Position, velocity, target, and colour each occupy a separate buffer rather than one struct per particle. On the GPU, asking for the x coordinate of all particles is more common than asking for all information about particle n.

### 3. Lettering

"Merry Christmas" is rendered in a system font onto an offscreen canvas, scanned pixel by pixel, and the opaque points are sampled as target positions.

The first version sampled too few points, so the letters looked fragmented. Because the particle count is fixed, a larger font size and thicker strokes mean each particle covers more area on average. The final approach permits repeated sampling—several particles can be assigned to the same position and brighten it by superposition rather than filling the shape with quantity.

Return from the lettering needs no additional animation: restore the target positions to their places on the tree and the springs carry the particles back.

### 4. Why the music box sounded like an electronic keyboard

The first version used integer harmonics—the fundamental, twice, and four times. It sounded like an electronic keyboard rather than a music box. Investigation showed that a real tine vibrates inharmonically: the partial ratios are not integer relationships, and the higher partials decay faster.

```swift
// Music box timbre: modelled on the bending modes of a free-clamped metal bar
//
// A real music box tine is a metal reed fixed at one end, and its bending
// partials are **not integer multiples** but an inharmonic sequence:
//     f1 : f2 : f3 : f4 ≈ 1 : 6.27 : 17.55 : 34.39 (free-free bar)
//     a real music box, clamped at the root, is perceptually close to 1 : 2.76 : 5.40 : 8.93
//
// This non-integer ratio produces the metallic "ting"; integer multiples sound
// like an electronic keyboard or a toy music box.
//
// Higher partials decay faster (higher modes are more heavily damped), so the
// decay coefficient decreases with each partial.
appendPartial(f,        gain * 1.000, decay: 1.00, into: &voices)
appendPartial(f * 2.76, gain * 0.140, decay: 0.48, into: &voices)
appendPartial(f * 5.40, gain * 0.045, decay: 0.30, into: &voices)
appendPartial(f * 8.93, gain * 0.018, decay: 0.20, into: &voices)
```

Beyond timbre there is one further detail: tracks join seamlessly. Originally each track ended with a two-second pause before the next began; the pause felt obtrusive and was removed.

### 5. The same defect fixed three times

The base of the tree kept being cropped.

The first and second attempts were parameter adjustments: move the lower framing boundary up a little. That worked, but switching to another device or another prototype build cropped it again.

The third time, I stopped and examined where the boundary value came from. It was an estimate—the position of the lowest branch minus a fixed offset. But branches droop at their tips, so the true lowest point is below the base of the trunk. The estimate was too high, and the base was always cut off slightly.

The fix computes the true lowest point analytically from the branch formula rather than estimating it. The framing logic was also changed from "relative to the total screen height" to "relative to the usable area after subtracting the top and bottom interface"—the original calculation never included the height of the bottom interface at all.

```swift
// Framing parameters (portrait, iPhone 852 pt high):
// topUiHeight 165 / bottomUiHeight 112 / topFrac 0.03 / bottomFrac 0.97
// The tree spans roughly 19% to 87% of the screen; the lowest ring of branches is complete and the crown meets the star.
```

Since then I have kept one sentence for myself: if the same defect is not fixed after three attempts, the fix is in the wrong place.

## Verification and Distribution

There is no cloud deployment; verification is local:

- **Frame rate**: three particle tiers (8k, 16k, 30k) hold a steady 60 fps on the target device; the trunk, base, and rim added later still hold 60 fps at a 4× CPU slowdown
- **Phase verification**: during debugging a launch argument forces a particular phase, so the system date need not be changed

```bash
xcrun simctl launch ... -phase waiting|lightingN|christmas|afterglow
```

- **Visual review**: three rounds of screenshot comparison, each recording the problem found and the change made
- **Accessibility**: VoiceOver narration changes with the date; with Reduce Motion enabled, auto-rotation, snowfall, and breathing are disabled

Distribution is personal use only and does not go through the App Store. Installing on a physical device requires signing in to a signing account in Xcode—this step has not yet been done and is the only outstanding item on the project.

## Conclusion

This is a one-year project that ends after 2026. It is currently at the on-device tuning stage.

Technically, it was the first time I worked through every part of a GPU particle system end to end: parametric generation, compute physics, render pipelines, and real-time audio synthesis. That experience transfers directly to other work.

From a product standpoint, the most valuable result was the set of design principles—it demonstrated that deciding what not to build constrains a project more effectively than deciding what to build.
