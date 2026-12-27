# SERV: what we tried, what worked, what failed

Numbers come from the development build, whose renderer is not public.
Scenes are named Home (number of photos). Most results are single runs on Home (320). Held-out photos were also used to choose settings.

Two kinds of score appear below. **Judge** scores the exported PLY alone (the paper's numbers). **Trainer** scores
include exposure correction and are several dB higher. Never compare one with the other.

## Best settings tested

### v7 (current default, `serv/serv_v7.json`)

16,000 SERV steps, then 5,000 sparsify and 9,000 refine. Home (320): 600k cap, 180k final splats, SH degree 1,
photos downscaled 4×, every 8th photo held out.

| Judge scores | SERV LPIPS | MRNF LPIPS | SERV PSNR | MRNF PSNR |
|---|---|---|---|---|
| Home (320) | **0.2050** | 0.2082 | 24.72 | **25.35** |
| Home (2,514) | **0.1914** | 0.1916 | 25.52 | **26.15** |
| Home (3,542) | **0.2244** | 0.2256 | 25.67 | **26.33** |
| Home (256) | 0.1656 | **0.1631** | 26.30 | **26.58** |

Main values: clearance 1.35, reach 0.92, aspect limit 128, opacity tax 0.26, texture split 2.5, photo focus 0.5,
clearance kept in sparsification (only splats below 0.3 opacity).

### Variants for one goal, Home (320)

| Goal | Change from the v7 family | Gain | Cost |
|---|---|---|---|
| Flattest walls, least fog | edge-depth 10 + wide 2 | fog 0.51% → 0.20%, bent wall patches 8% → 2% | +0.004 LPIPS, loses a thin glass edge |
| Thinner walls (v8) | single-image normal prior 0.02, kept through sparsification | wall thickness 5.9% → 4.1% | +0.0015 LPIPS, needs an external model |
| Small details | sampled splits | contrast of a small ceiling detail 0.54 → 0.68 | damages the glass edge |
| Small details, rare views | wide flatness 1 + photo focus 0.5 | detail contrast 0.81–0.83 (MRNF 0.69) | loses the glass edge |

v8 is not adopted. On Home (2,514) it cost 0.15 dB and 0.0014 LPIPS (trainer). Its sparsification half needs a trainer
option that the public code does not have.

## What gave results

| Idea | Evidence |
|---|---|
| Depth supervision from SfM tracks | Early version: turning it off took LPIPS 0.125 → 0.141 and made sparse depth error about 8× worse |
| Signed agreement instead of gradient size (early version) | Removing it took LPIPS 0.151 → 0.161 on Home (140). See the split score note below |
| Clearance between cameras and SfM points | Turning it off: novel-view fog on Home (320) 0.5% → 1.9% (7k steps) |
| Keeping clearance during sparsification, on faint splats only | Kept both a small detail and the glass edge |
| Systematic photo resampling | Independent draws skipped about a third of photos and cost 0.36 dB on Home (2,514) |
| Plane attraction only across gaps in the point cloud | Straightened a bowed white wall without pulling reflections on tiled walls into a popping sheet |
| Extra constraint on late colour from photos (early) | Extreme false colours down 89%, same LPIPS |

Early result on Home (140) at 7k: LPIPS 0.123 against 0.133 for stock MRNF, with 18% fewer splats. Much of
the PSNR and depth gain also appeared when MRNF was given the same two losses.

## Split score: it does not do what the name suggests in v7

The split score adds an agreement term (do views keep leaning the same way?) and 2.5 × the photo-error energy.
An audit of recorded v7 splits on Home (320) found that energy supplies a median 99.5% of the score and agreement
under 0.1%. The longest axis is chosen about 94% of the time. A second review agreed. So in v7, splats split mainly
because their error is high. Tests that changed only the agreement or exploration terms (view averaging, carried
votes, rare-view exploration) did not test much. Making agreement a scale-free gate on energy is proposed and untested.

## What failed

| Tried | Why it was dropped |
|---|---|
| Deleting splats in front of SfM points | Removed glass, −0.17 to −0.25 dB |
| Extra opacity cost on the front layer; one surface per ray | White walls turned see-through, or no fog gain |
| Flatness prior on depth only | Training broke (about 19 dB) |
| Single-image depth prior | More fog on plain walls: its scale is fitted where walls have no points |
| Half opacity step | Less popping at 7k, mostly gone at 30k, glass edge broke |
| Direction filters on view-dependent colour (two versions) | Damaged the glass edge or enlarged popping |
| Correcting colour when two splats swap draw order | Missed the real cases, −0.17 to −0.22 dB |
| Removing layers by testing what shows through them | No real patch was flagged |
| Extra depth displacement in splits; faster haze fade | Worse LPIPS, or removed real detail |
| Longer or shorter vote memory, favouring rare views | No clear gain (see the split score note) |
| Limiting how far split children inherit displacement | Near haze 88% → 70%, but widths regrew and detail got worse |
| Filtering width growth by what photos can see | Stopped offline: hurt held-out detail |
| Depth of blank walls from photos alone | Not reliable enough to train on |
| Rewriting wall splats in a frozen model | Right geometry offline, but colour or renderer checks failed |
| Flat patches added after training | Rejected on principle: everything in a model must come from training |

## Where the haze comes from

- A near layer forms in the first 800 steps: splits push children away from their seeds, then fitting widens them.
- On blank walls, a white sheet in front of the wall looks the same in every photo. Photos cannot choose.
- The clearance rule can push a blank wall too deep, and a single sparse point can shelter a cloud near the camera.
- Sparsification lowers median opacity sharply (0.23 → 0.03 before the second prune).

## Public benchmark

Mip-NeRF 360, 30,000 steps, 3,333,333 splat cap cut to 1,000,000, SH degree 1, every 8th photo held out. SH1
scores are not comparable with published SH3 ones. Measured with a working copy of the port that has extra test switches, not yet pushed.

| Scene | Method | PSNR ↑ | SSIM ↑ | LPIPS ↓ | Train min | GPU GiB |
|---|---|---|---|---|---|---|
| Kitchen | SERV | **30.92** | 0.9239 | 0.1183 | 17.8 | 4.0 |
| Kitchen | MRNF | 30.52 | 0.9242 | 0.1184 | 9.8 | 2.3 |
| Bicycle | SERV | **25.01** | **0.7801** | **0.2001** | 8.7 | 3.6 |
| Bicycle | MRNF | 24.63 | 0.7771 | 0.2062 | 4.9 | 2.2 |

The PSNR gain comes from SERV's update rule and priors, not its splitting. Full ablation: `SERV_HISTORY.md`,
section 9.

## Open problems and next experiments

1. Put the split score's two terms on the same scale, then retest agreement.
2. Let the pruning score look at the photo error. Today it only measures how much the render changes.
3. Limit rotation steps on thin splats, and review the view-axis thinning (median aspect 123 against a cap of 128).
4. Replace the distance-to-points clearance with constraints from actual camera sightlines.
5. Remove the 14,000-step sparsification stage. The goal of one training with no separate pruning is not reached.
6. More public scenes and several seeds, and separate the update rule from its priors.

## Measuring traps

- Fog numbers come from a CPU renderer that keeps splats very close to the camera, which a viewer hides. On
  Home (320), hiding splats within 0.1 scene units lowers MRNF's 5.16% to 4.20% and SERV's 0.52% to 0.46%.
- LichtFeld ignored `test_every` in a config file; only the command-line flag changed the split.
- Repeated runs differ by about 0.1 dB, and the fog figure by about a point.
- Whole-image scores barely show popping, a missing glass edge or an opaque wall over a mirror. Look at the model.
