# SERV: the development record

Scenes are private indoor captures, named **Home (number of photos)**. Results marked * use a public dataset.
Every recorded training run with its settings and scores is in `SERV_RUNS.csv`.

Numbers come from the development build, whose renderer is not public, except section 9, which measures the
port to the public renderer. In the run ledger, `settings` lists the `SERV_*` environment variables without the prefix; some
belong to experiments that are not in the public code.

## How to read scores

- **Judge**: the exported PLY alone. **Trainer**: with exposure correction, several dB higher. Never mix them.
  Numbers below are judge unless marked.
- Home (320) is the test scene: 280 training and 40 held-out photos, 180,000 splats. Larger scenes: Home (2,514) with
  1.5M splats, Home (3,542) with 1.8M, Home (256) with 450,000. Home (140) is an early scene.
- Most entries are one run. Held-out photos were also used to choose settings.
- Repeats differ by about 0.1 dB and the fog figure by about a point.

## 1. Lineage

| Date (Dec 2026) | Version | What it added | Outcome |
|---|---|---|---|
| 11–12 | First version | signed votes, agreement splits, track depth, view-direction centering | Home (140) 7k LPIPS 0.151 → 0.123 (MRNF 0.133) |
| 12 | Clear, Halo, Reed | clearance, two-hit pricing; Reed rebuilds panels after training | Reed dropped: everything must come from training |
| 12 | Local15, Tint15 | paired-edge depth; late colour from photos | extreme false colours −89% |
| 12–13 | Tint30, Near30, Gleam30 | clearance reach, filament, gleam | thin glass edge recovered |
| 13 | Line and ridge priors | five variants | no gain |
| 14 | Sheet v1–v3, **GapOnly** | plane attraction on blank walls, only across point-cloud gaps | GapOnly became the baseline |
| 14 | Swap correction, half opacity step, SH filters, transmission | four ideas | all rejected |
| 15 | First sparsified versions | adding the POPSpa stage | Home (320) LPIPS 0.224 → 0.210 |
| 15 | v2, v3a, v3b, v4, **v5** | motion and rate tries; error energy in the split score | v5 adopted |
| 15 | **v6** a–k | cloud push, opacity tax, screen-share penalty, local clearance | rejected on visual check |
| 16–17 | Wall and detail studies | flatness priors, clearance in sparsification | see section 4 |
| 17–18 | **v7** | reach 0.92, gated clearance in sparsification, photo focus | current default, used in the paper |
| 18 | **v8** | normal prior and depth-normal consistency | thinner walls; not adopted |
| 19–22 | Diagnostics and offline wall geometry | traces and CPU studies | nothing promoted |
| 26 | **SERV** release | port of v7 to the public FastGS renderer | released |
| 27 | Port benchmark* | Mip-NeRF 360 kitchen and bicycle | SERV ahead on PSNR, slower; see section 9 |

## 2. Presets v5 to v8

All use 16k regular + 5k sparsify + 9k refine.

| Setting | v5 | v6 | v7 | v8 |
|---|---|---|---|---|
| Clearance reach | 0.55 | 0.65 | 0.92 | 0.92 |
| Clearance in sparsification | off | off | 2, splats under 0.3 opacity | as v7 |
| Photo focus | off | off | 0.5 | 0.5 |
| Opacity tax | 0.26 | 0.50 (floor 0.20) | 0.26 | 0.26 |
| Spill | 0.08 | 0.14 | 0.08 | 0.08 |
| Cloud push / spill, flat, screen penalty | – | 0.32 / 10, 0.025, 3.0 | – | – |
| Local clearance, exact camera | – | on | – | – |
| Normal prior 0.02 through sparsification | – | – | – | on |

## 3. Scores by version (PSNR / LPIPS)

| Version | Home (320) | Home (2,514) | Home (3,542) | Home (256) | Home (140), 300k |
|---|---|---|---|---|---|
| v2 | – | – | – | 26.25 / .1707 | – |
| v3a / v3b | – | – | – | .1701 / .1690 | – |
| v4 | – | – | – | 26.29 / .1664 | – |
| v5 | 24.77 / .2049 | 25.52 / .1926 | 25.78 / .2241 | 26.30 / **.1652** | 27.08 / .1212 |
| v6 (best variant) | 24.78 / .2050 | 25.54 / .1923 | 25.82 / **.2238** | 26.29 / .1656 | 27.06 / **.1207** |
| v7 | 24.72 / **.2046** | 25.53 / **.1914** | 25.67 / .2244 | 26.30 / .1656 | not run |
| v8 | 24.71 / .2061 | 25.35 / .1929 | – | – | – |
| MRNF + POPSpa | **25.35** / .2082 | **26.15** / .1916 | **26.33** / .2257 | **26.58** / .1631 | 25.42 / .1328 |

- v7 is not the best LPIPS on every scene: v6 wins Home (3,542) and Home (140), v5 wins Home (256). The margins are
  within noise. v7 was chosen for small details, the glass edge and walls.
- Home (140) at 300k is where SERV beats MRNF most (+1.6 dB, −0.012 LPIPS, judge). Trainer PSNR there favours MRNF
  (29.56 against 29.16 for v5).
- Trainer, Home (2,514): v5 28.59 / .1903, v6 28.57 / .1899, v7 28.53 / .1890, v8 28.38 / .1904, MRNF 29.36 / .1894.

### Home (320), 30k steps, over time

| Version | PSNR / LPIPS |
|---|---|
| Tint30 / Near30 / Reach30 | 24.33 / .2239 · 24.27 / .2247 · 24.28 / .2242 |
| Gleam30 (two runs) | 24.40 / .2243 · 24.37 / .2241 |
| Sheet v3 (two runs) | 24.32 / .2232 · 24.36 / .2229 |
| GapOnly (two runs) | 24.40 / .2236 · 24.41 / .2234 |
| Relaxed aspect and angle | 24.41 / .2227 |
| First sparsified versions | .2160 · .2130 · .2122 · .2113 · .2103 |
| v5 | 24.77 / .2049 |
| v6 a → j | .2059 .2055 .2051 .2051 .2048 .2051 .2053 .2054 .2051 .2050 |
| v7 (two runs) | 24.72 / .2046 · .2048 |
| v8 | 24.71 / .2061 |
| MRNF without sparsification / with | 25.36 / .2226 · 25.35 / .2082 |

## 4. Best settings by goal (Home 320)

| Goal | Settings on top of v5 unless noted | Result | Cost |
|---|---|---|---|
| General use | v7 | .2046, glass edge 76–100% | PSNR −0.6 dB to MRNF |
| Glass edge | reach .92, sparsification clearance 2 under .5 opacity, photo focus .5 | 24.77 / .2051, edge 66–100% over repeats | older photo sampler |
| Flattest walls, least fog | `EDGE_DEPTH=10 EDGE_DEPTH_WIDE=2` | fog 0.51 → 0.20%, bent patches 8.1 → 2.1% | +0.004 LPIPS, glass edge lost |
| Small details, rare views | `REACH=0.92 SAMPLE_SPLIT=1 POPSPA_CLEARANCE=2 EDGE_DEPTH=10 EDGE_DEPTH_WIDE=1 PHOTO_FOCUS=0.5` | detail contrast .81–.83 (MRNF .69) | glass edge lost |
| A small detail from a new view | `REACH=0.92 SAMPLE_SPLIT=1 POPSPA_CLEARANCE=2` | only setting family that showed it | run variation large |
| Thinner walls | v8 | wall thickness 5.9 → 4.1%, front fog 14 → 10.5% | +0.0015 LPIPS, needs MoGe-2 |

## 5. What gave results

| Idea | Evidence |
|---|---|
| SfM track depth | turning it off: LPIPS .125 → .141, depth error about 8× worse |
| Adding the sparsification stage | Home (320) LPIPS .224 → .212, later .210 |
| Error energy in the split score | Home (256), one setting apart (v2 → v4): .1707 → .1664 |
| Signed agreement (first version) | removing it: Home (140) LPIPS .151 → .161 |
| Clearance | off: novel-view fog 0.5 → 1.9% (7k) |
| Clearance in sparsification, faint splats only | keeps both a small detail and the glass edge |
| Systematic photo resampling | independent draws skipped a third of photos, −0.36 dB on Home (2,514) |
| Sheet only across gaps | straight white wall without popping on a glossy tiled wall |
| Sampled splits | detail contrast .54 → .68 at no image cost, but hurts the glass edge |
| Late photo colour constraint | extreme false colours −89% at equal LPIPS |

## 6. The split score

In v7 the score is (agreement + exploration + 2.5 × error energy) × a length factor. An audit of recorded v7 splits,
checked by a second review, found that energy is a median 99.5% of the score, agreement under 0.1%, and the longest
axis is chosen about 94% of the time. So v7 splits mainly by photo error. That was not a loss: adding energy is what
moved Home (256) from .171 to .166. Agreement mattered in the first version, before energy was added.

So view-mean ranking, carried votes and rare-view exploration were never really tested: they only change the small
terms. Proposed: use agreement as a scale-free gate on per-view energy.

## 7. What failed

| Tried | Result |
|---|---|
| Hard-deleting splats in front of SfM points | broke glass, −0.17 to −0.25 dB |
| v6 cloud push and uniform opacity tax | hole in a blank ceiling, more wall curvature |
| Extra opacity cost on the front layer | see-through white walls, up to .217 LPIPS |
| One surface per ray | see-through, or no fog gain |
| Depth-only flatness prior | training broke: 19.0 dB |
| Dense flatness check | glass edge still 0–1% |
| MoGe-2 depth prior | more fog on plain walls |
| Normal prior 0.05 | worse LPIPS and detail |
| Higher opacity tax (early) | no gain |
| Half opacity step | popping gain gone at 30k, glass edge 43% |
| Direction filters on view-dependent colour (two) | glass edge damaged, popping enlarged |
| Colour correction at draw-order swaps | missed real cases, −0.17 to −0.22 dB |
| Removal by what shows through | no real patch flagged |
| Carried votes, view mean, rare explore, shorter memory | no clear gain (see section 6) |
| Depth split, sparsification fade | worse LPIPS, or removed real detail |
| Photo focus 0.8 | no gain |
| Delaying the growth cap | mixed, worse on 25 of 40 photos |
| Limiting inherited split displacement | near haze 88 → 70%, widths regrew, detail worse |
| Width-growth filter from visibility | stopped offline: worse held-out detail |
| Clearance grid resolution | not the cause |

## 8. Where the haze comes from, and wall studies

- A near layer forms in the first 800 steps. Three children of two seeds caused the first jump; fitting then widens them.
- A white sheet before a white wall is identical in every photo.
- The clearance rule pushes a blank wall deeper, and one sparse point can shelter a cloud of hundreds of splats near
  the camera.
- A bad opening can fit a held-out view badly while training views stay fine.
- Sparsification drops median opacity 0.23 → 0.03.

| Offline study | Answer |
|---|---|
| Can photos alone give wall depth? | not reliably |
| Continue surfaces from neighbouring points? | works on synthetic data; no real target qualified |
| Use camera sightlines instead of the clearance grid? | found all 23 known obstructions; blank panels unresolved |
| Move existing splats onto the true wall? | geometry works; colour or renderer checks fail |
| A new clearance rule on a frozen model | failed one gate |
| Depth from faint wall texture | 30% of blank tiles accepted, 47% correct |

**Audit findings, mostly untested**
- Pruning scores how much the render changes, never whether the photo gets better.
- Rotation steps ignore splat shape; thinning along the view takes median aspect to 123 (cap 128, MRNF 7.3).
- A split opens a gap in solid splats. Optimizer memory is about 8 observations. Rotation rate is not annealed.
- Adding the track loss to MRNF gave 5.5× better depth and a clear raised view, but −0.30 dB.

## 9. Public benchmark*

Mip-NeRF 360, 30,000 steps, 3,333,333 splat cap cut to 1,000,000, SH degree 1, every 8th photo held out. SH1
scores are not comparable with published SH3 ones. LPIPS is v0.1 with VGG16. Kitchen uses `images_2` (244 training, 35 held out),
bicycle `images_4` (169 and 25). Measured with a working copy of the port that has extra test switches, not yet pushed. At 180,000 splats on kitchen its SERV matched the released code. One run per
row, except the MRNF baseline, which was repeated.

| Kitchen | PSNR | SSIM | LPIPS | Train min | GPU GiB |
|---|---|---|---|---|---|
| A: Adam + MRNF growth (MRNF) | 30.52 | 0.9242 | 0.1184 | 9.8 | 2.31 |
| A repeat | 30.53 | 0.9243 | 0.1185 | 10.2 | 2.33 |
| B: Adam + SERV growth | 29.98 | 0.9228 | 0.1196 | 14.7 | 3.48 |
| C: SERV update + MRNF growth | 30.93 | 0.9244 | 0.1195 | 18.3 | 3.86 |
| D: full SERV | 30.92 | 0.9239 | 0.1183 | 17.8 | 4.01 |
| D, priors off | 30.11 | 0.9217 | 0.1200 | 14.4 | 3.33 |
| A on its own default schedule | 30.40 | 0.9230 | 0.1206 | 11.0 | 2.37 |

| Bicycle | PSNR | SSIM | LPIPS | Train min | GPU GiB |
|---|---|---|---|---|---|
| A: Adam + MRNF growth (MRNF) | 24.63 | 0.7771 | 0.2062 | 4.9 | 2.19 |
| A repeat | 24.64 | 0.7771 | 0.2060 | 4.9 | 1.81 |
| B: Adam + SERV growth | 24.63 | 0.7826 | 0.1920 | 7.8 | 3.30 |
| C: SERV update + MRNF growth | 25.04 | 0.7773 | 0.2099 | 8.2 | 3.58 |
| D: full SERV | 25.01 | 0.7801 | 0.2001 | 8.7 | 3.62 |
| D, priors off | 24.69 | 0.7776 | 0.1996 | 7.5 | 3.06 |
| A on its own default schedule | 24.57 | 0.7710 | 0.2165 | 5.1 | 1.76 |

What each part adds (PSNR in dB / LPIPS change; lower LPIPS is better):

| Change | Kitchen | Bicycle |
|---|---|---|
| Update rule, with MRNF growth (C − A) | +0.40 / +0.0010 | +0.41 / +0.0038 |
| Update rule, with SERV growth (D − B) | +0.94 / −0.0013 | +0.38 / +0.0081 |
| Growth, with Adam (B − A) | −0.55 / +0.0012 | −0.01 / −0.0141 |
| Growth, with SERV update (D − C) | −0.01 / −0.0012 | −0.04 / −0.0098 |
| Priors (D − D with priors off) | +0.81 / −0.0016 | +0.32 / +0.0006 |

- The PSNR gain comes with SERV's update rule and priors. SERV's growth adds no PSNR; it improves LPIPS on bicycle.
- The update rule alone makes LPIPS worse in three of the four comparisons.
- "Update rule" includes SERV's priors, which follow it here. Running C with priors off would separate them.
- "Priors off" turns off the sheet, width, depth, chart, photo and sparsification priors, spill and opacity tax. A few
  smaller terms stay on.
- SERV takes about 1.8 times as long as MRNF and more GPU memory on these scenes. Times and memory for B and C are
  probably inflated.
- Bicycle got no trial births: SERV found no trial sites there.
- The two baseline runs differ by at most 0.009 dB and 0.0002 LPIPS. That is repeat noise, not variation across seeds.

At 180,000 splats on kitchen, the released code (two runs each) scored SERV 29.92 and 29.91 dB, LPIPS 0.1584 and
0.1586, against MRNF's 29.39 and 29.38 dB, 0.1610 and 0.1607 on its own 20k + 10k schedule.

## 10. Open problems

1. Finding blank walls from the photos.
2. PSNR behind MRNF on all four private captures (0.28–0.66 dB).
3. The 14,000-step sparsification stage is still needed.
4. Pruning that looks at the photo; the split score's scale; rotation and thinning.
5. About 30 settings, chosen on few scenes. Tensor memory about 1.8× MRNF.
6. More public scenes, several seeds, and the update rule with priors off.

## 11. Measuring cautions

- The fog figure (0.52% SERV, 5.16% MRNF on Home 320) comes from a CPU renderer that keeps splats very close to the
  camera, which a viewer hides. Hiding splats within 0.1 scene units gives 0.46% and 4.20%.
- Results about small details rest on 4–6 photos.
- LichtFeld ignores `test_every` in a config file; use the command-line flag.
- Whole-image scores barely show popping or a missing glass edge. Look at the model.
