---
title: Wireless Power for a Cylindrical Mouse Homecage
category: RF · Research
period: Sep 2025 – Present
order: 2
summary: >-
  A 13.56 MHz wireless power system that lets an optogenetic implant on a freely moving mouse draw power
  anywhere in a round cage. Phase 1 compared six designs in HFSS; two horizontal ring resonators held coupling
  within 1.1 dB across the cage. Phase 2 scaled the design to a 20 cm cage, accounted for head tilt, set build
  tolerances, and moved to a physical prototype.
card_summary: 13.56 MHz wireless power for implants in a round mouse cage. Resonator design validated across head position and tilt, now being prototyped.
role: Research Assistant (design, simulation, analysis and prototype testing)
team: AXIS Lab, WashU · Advisor Prof. Yingying Fan
status: "Prototype in progress: transmit coil built and measured, resonator rings next"
tags: [RF, Wireless Power, Research]
tools: [Ansys HFSS, MATLAB, Python, Coupled-circuit modeling, Monte Carlo tolerance analysis, VNA measurement]
thumbnail: /assets/projects/wpt-homecage/cover.jpg
thumbnail_alt: HFSS models of single and dual ring resonators inside a cylindrical cage
hero: /assets/projects/wpt-homecage/variants-v1-v3-v6.jpg
hero_alt: HFSS geometry of the baseline, single-ring and dual-ring designs
hero_caption: "Three of the six Phase 1 HFSS designs: transmit coil only (V1), one ring resonator (V3), and the dual-ring design (V6)."
links:
  - label: Phase 1 report (PDF)
    url: /assets/projects/wpt-homecage/report.pdf
highlights:
  - value: 41 → 4.3
    label: Strongest-to-weakest coupling at 45° head tilt, transmit coil alone vs with two rings
  - value: 0.7 dB
    label: Phase 1 coupling variation over 30–70 mm head height, vs 11.7 dB with one ring
  - value: ≤ 3%
    label: Hand calculations and analytic models vs HFSS
  - value: 92%
    label: Power delivered by the worst 5% of simulated builds after bench tuning
---

## Overview

Wireless optogenetic implants let neuroscientists stimulate the brain of a mouse that's moving freely instead of tethered to a bench. They still need continuous power, and the power has to reach the implant wherever the mouse walks or rears. Existing wirelessly powered cages, like the EnerCage family, are all rectangular. Many behavioral experiments use round enclosures (open field arenas, water mazes, fear-conditioning chambers), and none had a power system designed for that shape.

The project has run in two phases:

- **Phase 1 (Sep 2025 – spring 2026), simulation.** I validated my HFSS method on a published cage, then compared six resonator designs for a 100 mm-diameter cylinder.
- **Phase 2 (Fall 2026), toward a real cage.** The cage grew to 20 cm, and my work expanded to head tilt analysis, analytical modeling, manufacturing tolerances, physical cage construction, and prototype characterization.

## Phase 1: Simulation

My Phase 1 target was a 100 mm-diameter, 260 mm-tall cylindrical cage at the 13.56 MHz ISM frequency, powering a receive coil no larger than 10 mm at head heights of 30–70 mm, with a goal of 50 mW delivered to the implant.

### Step 1: Validate the method on a published design

Before designing anything new, I reproduced the EnerCage-HC2, a published rat homecage that uses four tilted, segmented copper-foil resonators around the cage. If my HFSS model could match its behavior, I could trust the same method on my own designs.

<div class="gallery two">
{% include figure.html src="/assets/projects/wpt-homecage/enercage-geom-baseline.jpg" caption="Baseline: transmit coil L1 under the cage, receiver at 70 mm." class="light-bg" %}
{% include figure.html src="/assets/projects/wpt-homecage/enercage-geom-resonators.jpg" caption="Full reproduction with the four tilted resonators L21–L24." class="light-bg" %}
{% include figure.html src="/assets/projects/wpt-homecage/enercage-h-baseline.jpg" caption="Baseline magnetic field at 70 mm: weak, max 0.143 A/m, concentrated at the center." class="light-bg" %}
{% include figure.html src="/assets/projects/wpt-homecage/enercage-h-resonators.jpg" caption="With resonators: 4.7× stronger (max 0.675 A/m) and spread across the cage." class="light-bg" %}
</div>

My first full model reached only −48 dB. Working through it, I found three modeling errors: one segmentation capacitor set to 1000 pF instead of 130 pF, which split the resonance into two weak peaks; a receiver resonator modeled as a zero-thickness sheet (needed to avoid mesh failures), which required retuning its capacitor; and a port that wasn't electrically connected on both sides. Fixing these and retuning brought the model to **−17.4 dB at 13.6 MHz**, a 30 dB improvement.

{% include figure.html src="/assets/projects/wpt-homecage/enercage-s21-progress.png" caption="S21 vs frequency: baseline (blue), first resonator model (green) and the final tuned reproduction (red/black), peaking near 13.56 MHz." class="light-bg" %}

The reproduction still sits about 9 dB below the paper's reported 14% efficiency. I traced that gap to known simplifications: the sheet-modeled receiver, a single-pass mesh forced by the 16 GB memory limit of the student HFSS license, a 1000 Ω load port instead of the paper's 45–89 Ω, and no matching network. The qualitative behavior matched: a clear resonance at 13.56 MHz, a much more uniform field, and the self-localizing effect where the nearest resonator dominates. That was enough to trust the method for comparing designs.

### Step 2: Six designs for a round cage

All six variants share the same 100 mm, 3-turn transmit coil at the cage bottom and a 10 mm, 8-turn receive coil.

| # | Design | Peak \|S21\| | What it showed |
|---|---|---|---|
| V1 | Transmit coil only | −30.2 dB | Baseline; far too weak on its own |
| V2 | One horizontal ring, untuned | −13.7 dB | Ring works, but resonance landed at 14.92 MHz |
| V3 | One horizontal ring, tuned | −14.6 dB | Best peak, but strong only near the ring's height |
| V4 | V3 + resonator on the receiver | −16.9 dB | Slightly worse: over-coupling adds loss |
| V5 | Three tilted rings | −30.1 dB | No better than baseline (see below) |
| V6 | Two horizontal rings | −17.6 dB | Near-uniform coupling everywhere |

{% include figure.html src="/assets/projects/wpt-homecage/cyl-s21-all-variants.png" caption="S21 vs frequency for all six variants." class="light-bg" %}

#### A useful negative result: tilted rings don't work in a cylinder

The obvious first idea was to copy the EnerCage's tilted panels as tilted rings around the cylinder. In simulation they did nothing: −30.1 dB, the same as having no resonators. A tilted ring presents very little area parallel to the transmit coil at any given height, so mutual coupling stays weak. In a round cage, horizontal rings that fully overlap the transmit coil are the right topology.

{% include figure.html src="/assets/projects/wpt-homecage/v5-tilted-rings.png" caption="V5: three tilted rings at 120°, and a single tilted ring tested alone. Both matched the baseline." class="light-bg" %}

#### Peak vs. uniformity

A single tuned ring (V3) gives the strongest peak, but only near its own height: coupling fell by 11.7 dB as the receiver moved from 30 to 70 mm. For a mouse that walks, rears and grooms, the weakest spot in the cage matters more than the best one.

V6 places two rings that bracket the head-height range, near 30 mm and 70 mm. Each ring dominates when the receiver is close to it, and in between their fields add. The result is a nearly flat profile: **1.1 dB** of variation across the cage radius and **0.7 dB** over the full height range. V6 gives up 3 dB of peak coupling to V3, but its worst case (−18.9 dB) is **17 dB better** than V3's (−35.8 dB).

<div class="gallery two">
{% include figure.html src="/assets/projects/wpt-homecage/homogeneity-lateral.png" caption="Moving the receiver sideways: V6 (red) stays flat; V3 (green) varies by 6 dB." class="light-bg" %}
{% include figure.html src="/assets/projects/wpt-homecage/homogeneity-height.png" caption="Moving the receiver up: V6 stays flat; V3 drops 11.7 dB." class="light-bg" %}
</div>

### How it compares

Against the reproduced EnerCage, V6 gives up almost nothing in peak coupling (−17.6 vs −17.4 dB) while covering its cage far more evenly. The EnerCage reproduction varied by more than 17 dB across its cage, with dead zones near the walls; V6 stayed within 1.1 dB.

<div class="gallery two">
{% include figure.html src="/assets/projects/wpt-homecage/cross-comparison.png" caption="Coupling vs receiver position: EnerCage reproduction (blue) vs cylindrical V6 (red)." class="light-bg" %}
{% include figure.html src="/assets/projects/wpt-homecage/summary-bars.png" caption="Summary: peak coupling (left) and spatial variation, lower is better (right)." class="light-bg" %}
</div>

At V6's −17.6 dB (a 1.74% power ratio), delivering 50 mW to the load would need roughly **3 W** of transmitter input, assuming ideal rectification and no matching losses.

### What Phase 1 left open

- **Simulation only.** Absolute efficiency numbers are approximate given the 9 dB gap in the reproduction, but all designs were compared with the same method, so the ranking holds.
- **Frequency.** V6 resonates at 14.52 MHz, not 13.56 MHz.
- **Matching.** Input reflection is poor in every design because no matching network was modeled.
- **Coverage gaps.** The radial sweep stopped 10 mm short of the wall, the receiver was always horizontal (a real mouse tilts its head), and there's no tissue model for SAR.

Phase 2 took on most of this list.

## Phase 2: Toward a real cage (Fall 2026)

### What changed

- **A bigger cage, and a team.** Prof. Fan set the cage diameter at 20 cm. Nathaniel Bowman, a graduate student in the lab, is responsible for power delivery, while Krishna is developing the headstage electronics (laser, photodetector, and processing). I am responsible for the resonator design, electromagnetic simulation, coupling and tolerance analysis, physical cage construction, and prototype characterization.
- **The transmit coil moved to head height.** Phase 1 put the transmit coil at the floor. A floor coil alone gave about 25× variation in coupling across the cage even with the head level, so the 2-turn transmit coil now sits at about 40 mm, near the mouse's head.
- **A new metric.** Phase 1 compared designs by |S21| in dB, which depends on the ports and matching. In Phase 2 I switched to the standard coupling factor k, the property of the coil geometry used in the literature, and mapped it over every head position *and* tilt the mouse can take. The design figure is the ratio of the strongest to the weakest coupling in that region; the team's target is 5 or less.

Before the resonator work, I also answered an electrical question about wrapping the cage wall in a multi-turn winding: how many series capacitor "breaks" it needs to keep the current even. I derived a design rule, checked it against a distributed circuit simulation (both gave 4.4% current non-uniformity in a test case), and estimated the winding's stray capacitance from first principles. That study showed an unbroken winding would self-resonate near 13.56 MHz at about 9–10 turns, which pushed the design toward a low-turn transmit coil with separate resonator rings.

### Coupling across head position and tilt

I built a pipeline that exports HFSS fields for the transmit coil and rings and computes, in MATLAB, the coupling to a small receive coil at every head position in the cage and every tilt from 0° to 60°. Before trusting it, I checked it three ways: analytic field calculations (within 1–3%), a mesh-convergence test (under 0.6% change), and four independent HFSS runs with a real receive coil at chosen spots (all within about 2–3%).

{% include figure.html src="/assets/projects/wpt-homecage/tilt-uniformity.png" caption="Strongest-to-weakest coupling over the head region (within 8 cm of the cage center, 10–120 mm high) vs head tilt, from HFSS. Lower is more uniform." class="light-bg" %}

With the transmit coil alone, coupling varied about 6× with the head level and about 41× at 45° tilt. A ring at the top of the cage (115 mm) fixed most of that, and adding a second ring near the floor brought the variation to **4.3 or less up to 45° tilt**. At 60°, the coil alone and the top-ring design both have head orientations where coupling drops to zero; with both rings, it stays bounded (10.1).

One result was not obvious: the bottom ring on its own barely helps, because the weakest spot is at the top of the cage. Its value only appears in combination with the top ring. I also found the last centimeter next to the wall matters a lot: letting the head get within 1 cm of the wall instead of 2 cm roughly doubles to triples the variation at 15–30° tilt, so how close the headstage can get to the wall became a design input. An analytic coupled-ring model I wrote agreed with HFSS within about 2% across all of these cases.

### Designing for real parts

A design that only works with ideal parts is not buildable, so I made the analytic model match HFSS closely enough to replace it for tolerance studies.

- **Standard capacitors.** I picked off-the-shelf values (160 pF top, 120 pF bottom). HFSS confirmed the predicted ring currents within 0.5%.
- **Which part matters.** The top ring's capacitor is about 9× more sensitive than the bottom ring's. In a 2,000-build Monte Carlo study, ±2% capacitors moved the weakest-point coupling by about −6% to +7%.
- **Build precision.** I then asked how precisely the cage has to be built. Holding the transmit current fixed, ±1 mm errors in any ring or coil height or radius cost only 1–5% of power at the weakest point. The fragile part is the fixed matching network between the amplifier and the coil: a 1% error in one matching capacitor cuts delivered power to about 22%.

{% include figure.html src="/assets/projects/wpt-homecage/build-tolerance.png" caption="Left: power delivered after one build error, with the matching network left as designed. Right: 150 simulated builds with random capacitor (±5%), height (±2 mm) and radius (±1 mm) errors." class="light-bg" %}

That changed the build plan: bench tuning of each ring and the match is a required step, not an option. With tuning, the worst 5% of simulated builds still deliver 92% of design power, and the cage only needs ordinary precision (top ring height ±1 mm, transmit coil height ±2 mm, bottom ring ±5 mm, radii ±1 mm). The same model gave capacitor voltage ratings: about 600–850 V peak on the series matching capacitor and 200–280 V on the ring capacitors.

### First prototype

Before building, I hand-calculated every coil parameter and compared it with HFSS. The comparison also showed that HFSS's radiation boundary adds about 32 mΩ of false loss at 13.56 MHz, so it has to be removed when extracting resistance and Q.

| Quantity | Hand calculation | HFSS |
|---|---|---|
| Ring inductance | 659 nH | 662 nH |
| Ring Q (with capacitor) | 266 | 260 |
| Transmit coil inductance (1 MHz) | 2.19 µH | 2.21 µH |
| Coupling, transmit coil to top / bottom ring | 0.131 / 0.267 | 0.132 / 0.268 |

The first piece of hardware is the transmit coil, made from copper tape on the cage wall and sized to be electrically equivalent to the wire in the model. I've begun characterizing it on a vector network analyzer (VNA), measuring its inductance and mapping coupling with a small receive loop at points across the cage. Early results follow the predicted pattern across the cage, and I'm now refining the measurement setup (probe shielding and calibration) so the hardware can be compared with the model quantitatively.

## What's next

- Build the two resonator rings, tune them on the bench, assemble the full system and map its coupling.
- Model a tissue phantom for SAR and mouse detuning.
- Add closed-loop power control, and study an angled multi-coil transmitter for larger head rotations.

## What I learned

Phase 1 taught me to validate a simulation method before trusting it, and that negative results (tilted rings, receiver resonators) narrow a design as much as positive ones. Phase 2 taught me that a design is only as good as its sensitivity: the coil geometry I had optimized turned out to be forgiving, while a single matching capacitor was not. The prototype is now teaching the same lesson about measurement: the instrument setup deserves as much scrutiny as the model.
