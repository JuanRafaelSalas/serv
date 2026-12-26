# SERV

**Signed Evidence Ratio Voting**: an experimental training strategy for 3D Gaussian splatting in
[LichtFeld Studio](https://github.com/MrNeRF/LichtFeld-Studio).

Juan Rafael Salas Molina. AI contributors: Astra 6.3 (mathematical theory); Claude Opus 5.6 and Gemini Neon
(tuning, co-proposals and help).

[Web page](https://juanrafaelsalas.github.io/serv/) · [Paper (PDF)](paper/serv.pdf) · [Patch](serv-6b2dc48452.patch) · [LaTeX source](paper/serv.tex)

## Status

The patch is a port to LichtFeld Studio's public FastGS renderer. It builds, and short runs train and export.
**Its image quality has not been benchmarked.** The numbers below come from a development build whose renderer
is not public.

| Capture | SERV PSNR | MRNF PSNR | SERV LPIPS | MRNF LPIPS |
|---|---|---|---|---|
| Small room | 24.72 | 25.35 | 0.205 | 0.208 |
| Large A | 25.52 | 26.15 | 0.191 | 0.192 |
| Large B | 25.67 | 26.33 | 0.224 | 0.226 |
| Large C | 26.30 | 26.58 | 0.166 | 0.163 |

30k steps, equal final splat counts, four private indoor captures. MRNF wins PSNR on all four; LPIPS is about level.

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

## Help wanted

- Benchmarking the port, including public scenes such as Mip-NeRF 360.
- Closing the PSNR gap.
- Fog and bowing on plain walls.
- Fewer settings.

Licence: GPL-3.0-or-later (see `LICENSE`).
