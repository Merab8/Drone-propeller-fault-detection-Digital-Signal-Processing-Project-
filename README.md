# Drone Propeller Fault Detection 

A MATLAB-based **Digital Signal Processing (DSP)** system for vibration-based fault detection in drone propellers. The system processes simulated (and optionally external/real) vibration signals through **12-bit ADC emulation**, **40–400 Hz bandpass filtering**, **FFT spectral analysis**, **feature extraction**, and a **classification GUI**.

##  Project Overview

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

##  Key Features

- **Signal Modelling:** Generates representative waveforms for healthy and four faulty propeller conditions with controllable noise.
- **12-bit ADC Emulation:** Quantizes sampled signals into $2^{12} = 4096$ discrete levels to demonstrate finite amplitude resolution.
- **Digital Filtering:** Applies a 40–400 Hz bandpass filter to retain the target frequency band and suppress out-of-band noise.
- **Frequency-Domain Analysis:** Computes windowed FFT magnitude spectra to inspect dominant frequencies.
- **Feature Extraction & Classification:** Extracts signal energy ($E = \sum |x[n]|^2$) and frequency/time-domain features to classify propeller conditions.
- **Interactive GUI:** Built with MATLAB App Designer to visualize raw, noisy, filtered, and FFT plots alongside the predicted condition.


##  Data Note

- The initial project scope uses **simulated vibration signals** generated in MATLAB for controlled DSP demonstration.
- If testing with external real-world UAV datasets (e.g., *DronePropB* or *UAV-Realistic-Fault-Dataset*), keep large raw files out of Git and place only a small sample or download link inside `data/`.

## Datset
-Dataset for drone propeller fault detection is available at https://data.mendeley.com/datasets/xkvfjmm8zg/1

## References

1. A. V. Oppenheim and R. W. Schafer, *Discrete-Time Signal Processing*, 3rd ed., Pearson, 2010.
2. S. W. Smith, *The Scientist and Engineer's Guide to Digital Signal Processing*, California Technical Publishing, 1997.
3. MathWorks, *MATLAB Documentation: Signal Processing and Fast Fourier Transform (FFT)*, https://www.mathworks.com/help/
