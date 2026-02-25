---
title: Point Spread Function
tags:
    - DAH
    - imaging
date: "2026-02-20"
---
The point spread function (PSF) is the shape a single point in space makes in the image. The PSF of an optical microscope lens is also known as the Airy disk:

![[airydisk.jpg]]

Due to diffraction, the PSF appears to have radial bands of intensity, with minima in between.

More formally, given an object described by the distribution function $O(\mathbf{x})$ and a PSF, $h(\mathbf{x})$, the effect of the PSF on the final image, $I(\mathbf{x})$ is a convolution:

$$
\begin{aligned}
I(\mathbf{x}) &= (O * h)(\mathbf{x}) \\
              &= \int_{\mathbb{R}^2} O(\mathbf{x})h(\mathbf{r} - \mathbf{x})\mathrm{d}\mathbf{r}.
\end{aligned}
$$
We can define the contrast transfer function (CTF) as the Fourier transform of the PSF: $\hat{h}(\mathbf{k}) = \mathcal{F}\{h\}(\mathbf{k})$

Thus, by the convolution theorem
$$
\begin{aligned}
\mathcal{F}\{I\}(\mathbf{k}) &= \mathcal{F}\{O * h\}(\mathbf{k}) \\
                             &= \mathcal{F}\{O\}(\mathbf{k})\cdot\mathcal{F}\{h\}(\mathbf{k}) \\
         \hat{I}(\mathbf{k}) &= \hat{O}(\mathbf{k})\cdot\hat{h}(\mathbf{k}).
\end{aligned}
$$

Since the Fourier transform turns convolution into multiplication, it is often simpler to think in terms of the (frequency domain) CTF rather than the PSF.
