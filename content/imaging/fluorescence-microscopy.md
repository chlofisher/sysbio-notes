---
title: Fluorescence Microscopy
tags:
  - DAH
  - imaging
date: "2026-02-20"
---

Fluorescence microscopy images the excitation of fluorophores to observe the distribution of specific molecules within a sample. Fluorophores are excited by a specific wavelength of light, causing them to emit light at a longer wavelength, which is then measured by a detector.  

Since different fluorophores have different excitation and emission wavelengths, they can be imaged simultaneously without interfering with each other. This allows for multiplexing of samples, which can be used to observe co-localisation.

## Sample preparation

### Indirect immunofluorescence

Indirect immunofluorescence uses antibodies to attach fluorophores to proteins *in situ*. Two antibodies are used:

- a primary antibody against the protein of interest
- a secondary antibody, conjugated to a fluorophore (typically Alexa Fluor), which binds to the primary.

This two-antibody system amplifies the signal, as multiple secondary antibodies can bind to one primary. It also obviates the need to produce fluorescently labelled antibodies for the protein of interest, as the same fluorescent secondary antibody can be used for many experiments.

Immunofluorescence is however limited to being used only on fixed cells, so does not provide an opportunity for *in vivo* imaging.

### Genetically-encoded fluorescent proteins

Proteins of interest can be directly tagged by expressing them as a fusion with a fluorescent protein such as GFP. Using a genetically encoded GFP fusion protein allows for *in vivo* fluorescence imaging, without the need for fixation. This approach can be used to image dynamic cell processes, such as changes in localisation in response to signalling.

Care must be taken when multiplexing samples to avoid overlap between the absorption and emission spectra of the fluorophores. Failure to do so can result in bleed-through, which can give a false positive for co-localisation.

[FPbase](https://www.fpbase.org/) is a database of fluorescent proteins, containing information about their absorption and emission spectra.


## Widefield vs Confocal microscopes

### Widefield

In widefield microscopy, the entire sample is illuminated at once. This method can only capture thick sections along the $z$-axis, leading to "out-of-focus haze".

### Confocal
Confocal microscopy uses a focused laser to illuminate one specific point in the sample at a time. Scanning over many points to assemble a 3D image. Scanning confocal microscopes offer higher resolution, particularly along the $z$-axis, when compared to widefield.

![[widefield-confocal.webp]]

| Method    | Advantages                                                   | Disadvantages                               |
| --------- | ------------------------------------------------------------ | ------------------------------------------- |
| Widefield | - Images can be captured faster<br>- Requires simpler optics | - Low $z$-resolution<br>- Out-of-focus haze |
| Confocal  | - Much higher $z$-resolution                                 | - Slower and more complicated               |

![[confocal-vs-widefield-cell.webp]]


## Detectors
