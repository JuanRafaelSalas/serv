# SERV

**Signed Evidence Ratio Voting**: a new training strategy for 3D Gaussian splatting in
[LichtFeld Studio](https://github.com/MrNeRF/LichtFeld-Studio).

Juan Rafael Salas Molina. AI contributors: Astra 6.3 (mathematical theory); Claude Opus 5.6 and Gemini Neon
(tuning, co-proposals and help).

**[Get the code](https://github.com/JuanRafaelSalas/LichtFeld-Studio/tree/serv)** · [Web page](https://juanrafaelsalas.github.io/serv/) · [Paper (PDF)](paper/serv.pdf) · [Share your results](https://github.com/JuanRafaelSalas/serv/issues)

## Status

The code is a port to LichtFeld Studio's public FastGS renderer. It builds, and short runs train and export.
It has been benchmarked on two public scenes (below). The home numbers that follow come from our development build,
whose renderer is not public.

| Capture | SERV LPIPS ↓ | MRNF LPIPS ↓ | SERV PSNR ↑ | MRNF PSNR ↑ |
|---|---|---|---|---|
| Home (320) | 0.205 | 0.208 | 24.72 | 25.35 |
| Home (2,514) | 0.191 | 0.192 | 25.52 | 26.15 |
| Home (3,542) | 0.224 | 0.226 | 25.67 | 26.33 |
| Home (256) | 0.166 | 0.163 | 26.30 | 26.58 |

30k steps, equal final splat counts, four indoor captures. SERV has the better LPIPS on three of the four, by small
margins. PSNR is the next target, with 0.28 to 0.66 dB to close.

## Public scenes

Mip-NeRF 360, 30,000 steps, 3,333,333 splat cap cut to 1,000,000, SH degree 1, every 8th photo held out. SH1
scores are not comparable with published SH3 ones.

| Scene | Method | PSNR ↑ | SSIM ↑ | LPIPS ↓ | Train min | GPU GiB |
|---|---|---|---|---|---|---|
| Kitchen | SERV | **30.92** | 0.9239 | 0.1183 | 17.8 | 4.0 |
| Kitchen | MRNF | 30.52 | 0.9242 | 0.1184 | 9.8 | 2.3 |
| Bicycle | SERV | **25.01** | **0.7801** | **0.2001** | 8.7 | 3.6 |
| Bicycle | MRNF | 24.63 | 0.7771 | 0.2062 | 4.9 | 2.2 |

SERV has the higher PSNR on both, at about 1.8 times the training time and more GPU memory. Measured with a working copy of the port that has extra test switches, not yet pushed.
[Full tables and what each part adds](docs/SERV_HISTORY.md#9-public-benchmark).

## Try it

```
git clone -b serv https://github.com/JuanRafaelSalas/LichtFeld-Studio.git
cd LichtFeld-Studio
git submodule update --init external/libvterm
```

Build as for LichtFeld Studio, then:

```
python serv/run.py --exe build/LichtFeld-Studio.exe --data <COLMAP dataset> --out runs/serv
```

`SERV.md` in that branch has the details. The same change is also available as a
[single patch](serv-6b2dc48452.patch), and the paper's [LaTeX source](paper/serv.tex) is here too.

## Development record (for you and your AI assistant)

What we tried, what worked, what failed, and the settings behind each run. Point your LLM at these files before
you ask it to improve SERV:

- [docs/SERV_BRIEF.md](docs/SERV_BRIEF.md): start here. Best settings, what worked, what failed, open problems.
- [docs/SERV_HISTORY.md](docs/SERV_HISTORY.md): every version, scores by scene, dead ends, the public benchmark.
- [docs/SERV_RUNS.csv](docs/SERV_RUNS.csv): 313 recorded runs with their settings and scores.

## Help push it further

- More public scenes and several seeds.
- Pushing PSNR past MRNF.
- Even cleaner plain walls.
- Simpler training: fewer settings and a single stage.

Pull requests are welcome on the [`serv` branch](https://github.com/JuanRafaelSalas/LichtFeld-Studio/tree/serv).

Licence: GPL-3.0-or-later (see `LICENSE`).
