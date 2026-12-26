# Adaptive Noise Cancellation for Audio Signals using DSP

A Project-Based Learning (PBL) Digital Signal Processing project implementing **Adaptive Noise Cancellation (ANC)** on speech/audio signals using **NLMS**, **VSS-NLMS** (Variable Step-Size NLMS), and **ZA-NLMS** (Zero-Attracting NLMS) adaptive filters, with manual N-point DFT spectral analysis and waveform evaluation.

- **Course:** Digital Signal Processing (`23EECC303`, Semester V — Team C-13)
- **Faculty Mentor:** Dr. Nirmala S R
- **Institution:** School of ECE, KLE Technological University, Hubballi
- **Documents:** [Project Poster](./docs/DSP_Adaptive_Noise_Cancellation_Poster.pdf) · [Presentation](./docs/DSP_Adaptive_Noise_Cancellation_PPT.pptx)

---

## Project Poster
![Adaptive Noise Cancellation Poster](./images/poster_page_1.png)

## Problem Statement
Real-time speech communication is degraded by non-stationary background noise and acoustic echo. Fixed filters fail under changing environments. This project designs an adaptive DSP filter that dynamically updates coefficients to suppress noise while preserving speech intelligibility and minimizing distortion.

## Signal Parameters
| Parameter | Value |
| --- | --- |
| Signal Length | 8.2978 s |
| Sampling Frequency ($f_s$) | 16,000 Hz |
| Frequency Range | 0 – 8,000 Hz |
| Amplitude Range | -0.7190 to 0.9813 |
| Poster Filter Design | NLMS (`N = 128`, `μ = 0.1`) |
| PPT Comparison Config | Order `64` (NLMS, VSS-NLMS, ZA-NLMS) |

## Functional Block Diagram & NLMS Formulation
| Functional Block Diagram | NLMS Adaptive Filter Loop |
| --- | --- |
| ![Functional Block Diagram](./images/fig_05.jpg) | ![NLMS Block Diagram](./images/fig_15.png) |

**NLMS Weight Update:**
$$\mathbf{w}(k+1) = \mathbf{w}(k) + \frac{\mu}{\mathbf{x}^T(k)\mathbf{x}(k) + \varepsilon}\,\mathbf{x}(k)\,e(k)$$

**Algorithm Comparison:**
![Adaptive Filter Algorithms Comparison](./images/fig_09.png)

## Time & Frequency Domain Results
| Input Noisy Signal (Time Domain) | N-Point Manual DFT Spectrum |
| --- | --- |
| ![Time Domain Signal](./images/fig_01.png) | ![Manual DFT Frequency Spectrum](./images/fig_11.png) |

| NLMS Filtered Output | VSS-NLMS Filtered Output | ZA-NLMS Filtered Output |
| --- | --- | --- |
| ![NLMS Output](./images/fig_04.jpg) | ![VSS-NLMS Output](./images/fig_06.png) | ![ZA-NLMS Output](./images/fig_08.png) |

### Evaluation Summary
| Condition | Status | Decision |
| --- | --- | --- |
| Error power decreases | ✓ | Stable adaptation |
| Noise level audibly reduced | ✓ | Effective noise suppression |
| Filter divergence observed | ✗ | Not observed |
| Speech distortion low | ✓ | Acceptable output |

## Future Scope
- Real-time deployment on ARM Cortex, DSP processors, or FPGA hardware
- Integration with spectral subtraction or Wiener filtering for single-microphone white noise suppression
- Extension to voice assistants, video conferencing, and hearing-aid pipelines

## Repository Structure
```text
├── docs/
│   ├── DSP_Adaptive_Noise_Cancellation_Poster.pdf
│   └── DSP_Adaptive_Noise_Cancellation_PPT.pptx
├── images/
│   └── ... (poster, block diagrams, DFT spectra & NLMS/VSS-NLMS/ZA-NLMS plots)
└── README.md
```

## Team Members (Team C-13)
| Name | SRN | Roll No | Div |
| --- | --- | --- | --- |
| Nandan Shirur | 01FE23BEC119 | 325 | C |
| Utkaarsh Gupta | 01FE23BEC121 | 327 | C |
| Gouri V Kunchanur | 01FE23BEC128 | 334 | C |
| R Prerana | 01FE23BEC157 | 363 | C |
