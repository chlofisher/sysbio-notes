---
title: Diffraction-Limited Microscopy
tags:
  - DAH
  - imaging
date: "2026-02-20"
---

Resolution is defined as the minimum distance at which two point objects can be distinguished from each other. Conventional optical microscopes have a maximum lateral resolution of ~200 nm, and a maximum axial resoution of around ~500 nm.

| Direction | Formula                                                                 | Approx. value |
| --------- | ----------------------------------------------------------------------- | ------------- |
| Lateral   | $d_{\text{lateral}} = \frac{\lambda}{2n\sin\theta} = \frac{\lambda}{2 \cdot\text{NA}}$   | 200 nm        |
| Axial     | $d_{\text{axial}} = \frac{2\lambda}{n \sin^2\theta} = \frac{2 \lambda n}{\text{NA}^2}$ | 500 nm        |

- $\lambda$ is the wavelength of light
- $n$ is the refractive index of the medium ($n \approx$ 1.00 for air, 1.52 for oil)
- $\theta$ is the angle of light focused by the optics
- $\text{NA} = n\sin{\theta}$ is the **numerical aperture**[^1]. 

[^1]: Numerical aperture is related to the more familiar f-stop measurement seen on cameras by $f \approx 1/(2\cdot\text{NA})$

This is the **Abbe diffraction limit** (the exact physical derivation is interesting but irrelevant here).

Both $d_{\text{lateral}}$ and $d_{\text{axial}}$ have $\text{NA}$ in the denominator, meaning that increasing $\text{NA}$ increases the resolution. $\text{NA}$ can be increased by increasing the refractive index of the medium. Oil immersion offers increased resolution, as well as matching the refractive index of glass used in cover slips, decreasing refraction between the surfaces.

The Abbe limit approximately corresponds to the Rayleigh criterion, which says that two objects can be distinguished if one point is beyond the first minimum of the [[psf|point spread function (PSF)]] of the other. Closer than this, and the overlap between the two PSFs is such that in the image, the two objects appear to coalesce into one blob.

![[rayleigh-criterion.png]]

These two blobs can actually be separated via deconvolution (notice that the image at the bottom is elongated, suggesting it is in fact two overlapping points), but this is a difficult inverse problem.
