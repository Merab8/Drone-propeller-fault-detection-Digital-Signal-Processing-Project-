# Drone Propeller Fault Detection Using DSP (MATLAB)

A MATLAB-based **Digital Signal Processing (DSP)** system for vibration-based fault detection in drone propellers. The system processes simulated (and optionally external/real) vibration signals through **12-bit ADC emulation**, **40–400 Hz bandpass filtering**, **FFT spectral analysis**, **feature extraction**, and a **classification GUI**.

## 📌 Project Overview

Mechanical defects in unmanned aerial vehicle (UAV) propellers—such as imbalance, blade bending, cracks, or loose mounting—alter their vibration signatures. This project demonstrates how core DSP techniques can be combined in MATLAB to analyze noisy vibration signals and distinguish between **five operating conditions**:

1. **Healthy Propeller** – Baseline reference condition.
2. **Imbalance** – Uneven mass distribution affecting rotational-related frequencies.
3. **Bent Blade** – Blade-shape defect causing amplitude and harmonic shifts.
4. **Blade Crack** – Structural defect producing irregular/impulsive vibration components.
5. **Loose Mount** – Mounting issue introducing additional vibration components and modulation.

## ⚙️ DSP Pipeline

```text
Vibration Signal (Simulated / External Dataset)
        ↓
  Controlled Noise Addition
        ↓
  Discrete-Time Sampling (fs)
        ↓
  12-bit ADC Emulation (4096 Quantization Levels)
        ↓
  40–400 Hz Digital Bandpass Filter
        ↓
  FFT Spectral Analysis & Feature Extraction (Energy, RMS, Crest Factor, Kurtosis, etc.)
        ↓
  Fault Classification & GUI Visualization
```

## ✨ Key Features

- **Signal Modelling:** Generates representative waveforms for healthy and four faulty propeller conditions with controllable noise.
- **12-bit ADC Emulation:** Quantizes sampled signals into $2^{12} = 4096$ discrete levels to demonstrate finite amplitude resolution.
- **Digital Filtering:** Applies a 40–400 Hz bandpass filter to retain the target frequency band and suppress out-of-band noise.
- **Frequency-Domain Analysis:** Computes windowed FFT magnitude spectra to inspect dominant frequencies.
- **Feature Extraction & Classification:** Extracts signal energy ($E = \sum |x[n]|^2$) and frequency/time-domain features to classify propeller conditions.
- **Interactive GUI:** Built with MATLAB App Designer to visualize raw, noisy, filtered, and FFT plots alongside the predicted condition.

## 🗂️ Planned Folder Structure

```text
drone-propeller-fault-detection-dsp/
├── README.md
├── LICENSE
├── .gitignore
├── docs/          # Proposal PDF and screenshots
├── data/          # Dataset notes / small sample files
├── src/           # Core MATLAB DSP scripts
└── gui/           # MATLAB App Designer GUI (.mlapp)
```

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/drone-propeller-fault-detection-dsp.git
   ```
2. Open MATLAB and navigate to the project folder.
3. Run the main pipeline script (once added to `src/`):
   ```matlab
   run('src/main_pipeline.m')
   ```
4. Launch the graphical interface from `gui/PropellerFaultGUI.mlapp` via MATLAB App Designer.

## 📊 Data Note

- The initial project scope uses **simulated vibration signals** generated in MATLAB for controlled DSP demonstration.
- If testing with external real-world UAV datasets (e.g., *DronePropB* or *UAV-Realistic-Fault-Dataset*), keep large raw files out of Git and place only a small sample or download link inside `data/`.

## 🛠️ Tools & Requirements

- **MATLAB** (with Signal Processing Toolbox, if available)
- **MATLAB App Designer** (for the GUI)

## 👥 Team & Course Information

- **University:** University of Engineering and Technology (UET), Taxila
- **Department:** Department of Computer Engineering
- **Subject:** Digital Signal Processing (DSP)
- **Instructors:** Sir Asim Raheel (Course Instructor), Sir Shahid Ali Bhutta (Lab Instructor)
- **Team Members:**
  - Merab Butt (`24-CP-19`)
  - Daima Zahra (`24-CP-57`)
  - Laiba Babar (`24-CP-81`)

## 📚 References

1. A. V. Oppenheim and R. W. Schafer, *Discrete-Time Signal Processing*, 3rd ed., Pearson, 2010.
2. S. W. Smith, *The Scientist and Engineer's Guide to Digital Signal Processing*, California Technical Publishing, 1997.
3. MathWorks, *MATLAB Documentation: Signal Processing and Fast Fourier Transform (FFT)*, https://www.mathworks.com/help/