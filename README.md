# SERV

**Signed Evidence Ratio Voting**: a new training strategy for 3D Gaussian splatting in
[LichtFeld Studio](https://github.com/MrNeRF/LichtFeld-Studio).

Juan Rafael Salas Molina. AI contributors: Astra 6.3 (mathematical theory); Claude Opus 5.6 and Gemini Neon
(tuning, co-proposals and help).

[Web page](https://juanrafaelsalas.github.io/serv/) · [Paper (PDF)](paper/serv.pdf) · [Patch](serv-6b2dc48452.patch) · [LaTeX source](paper/serv.tex)

## Status

The patch is a port to LichtFeld Studio's public FastGS renderer. It builds, and short runs train and export.
**Nobody has benchmarked its image quality yet: be the first.** The numbers below come from our development build,
whose renderer is not public.

| Capture | SERV LPIPS ↓ | MRNF LPIPS ↓ | SERV PSNR ↑ | MRNF PSNR ↑ |
|---|---|---|---|---|
| Small room | 0.205 | 0.208 | 24.72 | 25.35 |
| Large A | 0.191 | 0.192 | 25.52 | 26.15 |
| Large B | 0.224 | 0.226 | 25.67 | 26.33 |
| Large C | 0.166 | 0.163 | 26.30 | 26.58 |

30k steps, equal final splat counts, four indoor captures. SERV has the better LPIPS on three of the four, by small
margins. PSNR is the next target, with 0.28 to 0.66 dB to close.

## Try it

```
git clone https://github.com/MrNeRF/LichtFeld-Studio.git
cd LichtFeld-Studio
git checkout 6b2dc48452
git apply ../serv-6b2dc48452.patch
git submodule update --init external/libvterm
```

Put the patch next to the clone, build as for LichtFeld Studio, then:

```
python serv/run.py --exe build/LichtFeld-Studio.exe --data <COLMAP dataset> --out runs/serv
```

`SERV.md`, added by the patch, has the details.

## Help push it further

- Benchmarking the port, including public scenes such as Mip-NeRF 360.
- Pushing PSNR past MRNF.
- Even cleaner plain walls.
- Simpler training: fewer settings and a single stage.

Licence: GPL-3.0-or-later (see `LICENSE`).
