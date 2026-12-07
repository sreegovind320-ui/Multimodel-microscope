<img width="1717" height="907" alt="image" src="https://github.com/user-attachments/assets/6c100244-3f3f-4e6e-8ccc-c6c098dd4a07" />
# Fourier Phase Contrast Bench

An interactive, real-time optical Fourier image processing simulator for **rotation-tuned liquid-crystal (LC) phase-contrast microscopy**. 

Built to run smoothly in the browser using real-time 2D Fast Fourier Transforms (FFT), this bench provides a computational digital twin for designing, calibrating, and experimentally validating nonlinear LC Fourier filters across biological and synthetic phase specimens.

![Fourier Phase Contrast Bench Preview](preview.png)

## Key Features

- **Real-Time 4-Stage Optical Fourier Chain:** Simulates coherent laser illumination, specimen phase modulation $\phi(x,y)$, 2D FFT back-focal-plane filtering, and inverse FFT CCD image formation at up to 60 fps (`128×128` or `256×256` grids).
- **Jones Calculus & Waveplate Chromaticity:** Models half-wave ($\lambda/2$), quarter-wave ($\lambda/4$), and direct LC cell rotation across wavelengths (`405 nm` – `650 nm`), comparing achromatic waveplates against fixed `633 nm` zero-order plates with retardance error $\Delta\Gamma_{\text{err}}$.
- **Nonlinear Liquid-Crystal Filter Models:**
  - Photothermal Disperse-Red-doped 5CB nematic LC (eigenmode decomposition $\theta_e, \theta_o$ and power-dependent isotropic clearing depth $d(P)$).
  - Dye-doped NLC (Methyl Red spectral coupling $\eta_{\text{MR}}(\lambda)$ and saturation).
  - Twisted-nematic LC (fixed $\pi/2$), ideal $\pm\pi/2$ phase plates, and spatial amplitude high-pass/low-pass masks.
- **Interactive Specimen & Calibration Tools:**
  - Built-in presets (*Onion epidermis*, *Cell with nucleus*, *Paramecium-like*, *Etched $\lambda/2$ square*) plus custom local image upload.
  - Side-by-side Bright Field vs. Phase Contrast split wipe, optimal phase/angle advisor, contrast inversion sweep curves ($0^\circ$–$180^\circ$), and DDNLC Z-scan calibration plots.
- **Experimental Validation:** Includes quantitative ROI contrast inversion benchmarks extracted from 480 frames of `532 nm` onion epidermis rotation trials.

## Getting Started

No build step or external dependencies are required—everything runs client-side in your browser.

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd fourier-phase-contrast-bench
   ```
2. **Launch the bench:**
   - Open `index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari), **or**
   - Serve locally with Python:
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`.

## Physics & References

The simulation implements scalar Fourier diffraction, Jones polarization matrices, and photothermal/photoisomerization LC phase modulation models based on:

1. C. S. Yelleswarapu et al., *"Optical Fourier techniques for medical image processing and phase contrast imaging,"* Opt. Commun. **281**(7), 1876–1888 (2008).
2. R. Porras-Aguilar et al., *"Polarization-controlled contrasted images using dye-doped nematic liquid crystals,"* Opt. Express **17**(5), 3417–3423 (2009).
3. C. S. Yelleswarapu et al., *"Phase contrast imaging using photothermally induced phase transitions in liquid crystals,"* Appl. Phys. Lett. **89**, 211116 (2006).
4. D. V. G. L. N. Rao et al., *"Common-path multimodal optical microscopy,"* Opt. Lett. **34**, 1243 (2009).

## Acknowledgments

- **Concept & Experimental Guidance:** Dr. Sai Muthukumar, SAI Labs, Department of Physics, Sri Sathya Sai Institute of Higher Learning (SSSIHL).

## License

This project is released under the [MIT License](LICENSE).

