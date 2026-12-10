# The Ultrafast Flow Bench

An interactive, single-page explainer for my MS thesis at DGIST:
**"Real Time GPU-Accelerated Ultrafast Flow Imaging: System Design, Validation and Potential Applications"**
(Advanced Ultrasound Research Laboratory, advisor Prof. Jaesok Yu).

**Live:** https://engrmnoman.github.io/ultrafast-flow-bench/

## What is on the page

- **System drawing:** the probe, the Verasonics Vantage 256 (analog front end, digital filters, local memory), the PCIe DMA link, the host workstation, and an NVIDIA RTX A6000 close-up. Click any part to read its role in the pipeline.
- **Plane-wave compounding (computed in the browser):** delay-and-sum beamforming on simulated RF. Try single angles, coherent vs incoherent summing, added noise, dynamic range, and lateral profiles with −6 dB width.
- **Adaptive EVD clutter filter (computed in the browser):** the thesis algorithm on a simulated phantom. It builds the 60 × 60 covariance, eigen-decomposes it, and lets you drag the K1/K2 cutoffs, view single components, and inspect any pixel's slow-time signal.
- **Measured results from the thesis:** stage timings (initial vs optimized GPU), CPU vs GPU speedup (1,827× end to end for kidney), memory hierarchy and Nsight metrics, numerical precision (double, single, int16), and in vivo kidney and mouse brain images.

Every panel says whether its numbers are measured, specified, computed, or assumed. The simulations show how each method works. They do not use the in vivo data.

## Run locally

Use any static file server, for example:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

The page is self-contained: one `index.html` plus four images. It loads only Google Fonts from outside.

## Platform (from the thesis)

Verasonics Vantage 256 · L7-4 and L22-14vX probes · NVIDIA RTX A6000 (48 GB, CUDA 11.7) · Intel Xeon W-2155 · MATLAB VSX with CUDA MEX.

## Author

Muhammad Noman · [engrmnoman.github.io](https://engrmnoman.github.io)
