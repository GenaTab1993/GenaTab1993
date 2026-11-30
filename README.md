# Hi, I'm Genady Tabachnik

I am a **Physics & Mathematics Graduate (B.Sc.) and Hardware Integration & Test Specialist**. I focus on system validation, hardware test automation, high-speed signal integrity & telemetry diagnostics, and electro-optical verification testing.

## Technical Skills

- **Embedded Linux & Hardware Bring-Up:** Register-level `I2C` driver development, Linux `sysfs` thermal/power diagnostics (`vcgencmd`, `dmesg`, `ethtool`, `ipmitool`), Allan Deviation noise-floor analysis, and Hardware Abstraction Layers (`HAL`).

- **Automation, Testing & Instrumentation:** Automated Regression Testing (`PyTest`), CI/CD Pipelines (`GitHub Actions`), Multi-threading script development, hardware device synchronization, safety loop integration, SCPI Protocol, PyVISA, GPIB, LAN, RS-232, UART, I2C, SPI.
- **Data Analysis, Signal Processing & ML:** Pandas DataFrames, NumPy, SciPy (curve fitting, digital filtering, and statistical BER/error estimation), PyTorch, Spectral Analysis (Real FFT), Signal Integrity (Eye Diagram, Jitter & Bathtub margin analysis), Anomaly Detection (MAD/Z-Score), Regex log parsing, and Matplotlib visualization.
- **Design & Simulation:** Ansys Zemax OpticStudio (Sequential Mode, lens optimization, OPD fans), LTspice (analog circuit simulation and transient analysis).
- **Lab Operations:** Cleanroom and ESD-sensitive environments, precision mechanical alignment, Acceptance Test Procedures (ATP), and root-cause failure analysis.

---


## Key Projects

### 🔗 [BME280 Live Telemetry & Hardware-in-the-Loop (HIL) Validator](https://github.com/GenaTab1993/bme280-telemetry-validator)
*Bare-metal register-level `I2C` driver, real-time 1 Hz web dashboard, and Linux system health validator on Raspberry Pi 3B+.*

- **Register-Level Silicon Bring-Up:** Engineered a standalone Python `I2C` driver from scratch without third-party wrappers, verifying chip signature (`0x60`) and extracting 26-byte factory NVM calibration coefficients.
- **Live Telemetry & Thermal Metrology:** Built a zero-dependency 1 Hz HTTP dashboard and Linux `sysfs`/`vcgencmd` monitor characterizing ambient drift (`-0.0605 °C/min`) and noise floor via Allan Deviation (`0.0036 °C` at `tau=1s`).
- **HIL & Automated Verification:** Integrated live hardware telemetry into the laser `LIV` safety-cutoff loop and verified functionality via a stateful mock `I2C` bus (`PyTest` + `GitHub Actions`).

### 🔗 [Multi-Instrument Automated LIV Test Executive](https://github.com/GenaTab1993/Optical-Automation-LIV-Data-Engine)
*Automated sweep infrastructure, data analytics pipeline, and hardware design files.*

*   **Multi-Threaded Control:** Built a concurrent architecture using Python's `threading.Event` to coordinate a Keithley SMU and a Keysight Optical Power Meter simultaneously, avoiding race conditions on the instrumentation bus.
*   **Asynchronous Safety Loop:** Integrated a live background thread to monitor sensor temperatures at ~6.6Hz, triggering a fast shutdown (`OUTP OFF`) if the system exceeds a hard 45°C safety limit.
*   **Data Post-Processing:** Developed a pipeline using **Pandas** for structured data cleanup and **SciPy** (`curve_fit`) to calculate laser threshold current and slope efficiency, drawing the final LIV curves alongside a residuals matrix.
*   **Automated Verification & CI:** Engineered a modular Python architecture (`liv_engine.py`) backed by an automated `PyTest` suite and `GitHub Actions` CI workflow validating thermal safety interrupts and curve-fit accuracy.

  
### 🔗 [Quantum Metrology Engine: Time-Variant HW Verification Framework](https://github.com/GenaTab1993/Quantum_Metrology_Engine)
*Automated electro-optical validation suite coupling deep learning architectures with quantum physics formalisms.*
* **Physics-Driven Deep Learning:** Engineered a multi-layer neural network (`PyTorch`) to model continuous Modulation Transfer Function (MTF) parameters and signal integrity tracks for industrial cameras.
* **Schrödinger Implementation Mode:** Developed a real-time data streaming pipeline to process transient high-frequency waveforms (operating at $50\text{Hz}$) by mapping incoming parameters as dynamically evolving quantum state vectors $|\psi(t)\rangle$.
* **Heisenberg Implementation Mode:** Implemented a continuous online calibration tracking loop to compensate for physical laboratory thermal drift over time, injecting stochastic perturbations directly into the active operator weight matrices $\mathbf{W_1}(t)$ and $\mathbf{W_2}(t)$.

### 🔗 [Quantum Metrology Engine: Open Systems Noise Dynamics Simulator](https://github.com/GenaTab1993/quantum-metrology-open-systems)

*An independent Python implementation of a quantum metrology simulation framework analyzing multi-particle registers under non-unitary environmental coupling.*

- **Generalized Mixed-State QFI Engine:** Developed a spectral Lyapunov solver utilizing the Symmetric Logarithmic Derivative (SLD) representation to accurately calculate parameter estimation sensitivity bounds across discrete clock cycles.
- **Authoritative Physical Tracking Loop:** Engineered a rigorous simulation pipeline tracking explicit density matrix parameter derivatives ($\partial_\theta\rho$) under independent amplitude damping Kraus channels (energy relaxation).
- **Formal Verification Baseline:** Implemented automated numerical checks verifying ideal Schrödinger-Heisenberg representation invariance down to machine precision ($10^{-15}$) alongside continuous Kraus-adjoint map trace duality validation.
- **Hardware-Driven Thermal Decoherence & Neural Compensation:** Extended the simulation pipeline with Qiskit and PyTorch to evaluate entangled Bell-state phase drift on a calibrated 127-qubit backend (`FakeBrisbane`) using live benchtop `BME280` temperature telemetry, alongside local vs. collective dephasing analysis and real-time neural phase stabilization.



> ⚠️ **Note on Development Status:** This repository represents an ongoing, active research framework. The computational modules, numerical experiments, and theoretical appendix benchmarks are not finalized and are subject to continuous optimization and structural adjustments in future versions.


### 🔗 [Camelot Electro-Optical Co-Simulation & Hardware Validation Engine](https://github.com/GenaTab1993/Camelot_Electro_Optical_Cosim)
*Automated co-simulation environment linking discrete transient electrical circuits with dynamic lens diffraction modulation profiles.*
* **Transient Circuit Actuation:** Modeled a low-side N-Channel MOSFET switching stage in Python (synchronized with LTspice telemetry data) operating at 50Hz with a rigid 10ms ON-pulse to capture active rail clamping and loop impedance variations.
* **Diffraction Resolution Evaluation:** Integrated automated extraction of polychromatic FFT MTF profiles up to the physical 144.92 cycles/mm Nyquist cutoff frequency bounded by a 3.45μm pixel pitch CMOS sensor.
* **Parametric Spec Verification:** Automated cross-validation tracking at the core 45.0 lp/mm inspection node, evaluating measured contrast scores against strict Acceptance Test Procedure (ATP) spec-limit compliance baselines (+40% minimum contrast).

### 🔗 [Theoretical Research & Visual Modeling of the Higgs Mechanism](https://github.com/GenaTab1993/Higgs-Mechanism-Particle-Physics)
*Final Course Project - Elementary Particles Course, Department of Physics and Mathematics, University of Haifa, 2021.*

- **Theoretical Literature Review:** Conducted a comprehensive review of electroweak symmetry breaking, local gauge invariants, and non-abelian Yang-Mills field theories based on standard particle physics bibliography.
- **Mathematical Physics Visualization:** Developed custom Python scripts using **NumPy** and **Matplotlib** to mathematically render and plot scalar field configurations, including the unstable local maximum and degenerate vacuum states (Mexican Hat Potential).
- **Phenomenological Illustrations:** Generated structural vector graphics to visually demonstrate spontaneous symmetry breaking concepts, phase transitions, and Goldstone boson elimination modes within the standard model framework.

### 🔗 [Telemetry-Log Root Cause Correlator](https://github.com/GenaTab1993/Telemetry-Log-Root-Cause-Correlator)
*Automated hardware validation pipeline linking OS communication errors with analog power-rail anomalies.*

- **Time-Domain Correlation:** Parses system logs via Regex to isolate lookback telemetry windows prior to PCIe Gen4-to-Gen2 link degradation events.
- **Robust Anomaly Detection:** Uses Median Absolute Deviation (MAD) and Z-Score thresholds to pinpoint voltage droop onset and calculate exact error lead time (`40.0 ms`).
- **Spectral Fault Isolation:** Applies Real FFT exclusively to active fault segments to prevent DC-step spectral leakage, isolating `120 Hz` switching regulator ripple.

### 🔗 [25G NRZ Signal Integrity Validator: Eye Diagram & BER Margin Estimator](https://github.com/GenaTab1993/25G-NRZ-Signal-Integrity-Validator)

*Python-based Signal Integrity (SI) and PHY validation simulation engine for high-speed 25 Gbps serial links.*

- **Physical Channel & Impairment Modeling:** Simulates 25 Gbps NRZ waveforms with Butterworth low-pass channel attenuation (ISI), Gaussian random timing jitter, and additive thermal/supply noise (AWGN).
- **Automated Clock Data Recovery (CDR):** Detects transition crossing phases via minimum mean absolute voltage to dynamically center the 2-UI persistence eye window at `1.0 UI`.
- **Statistical BER Bathtub Extrapolation:** Computes 3-sigma vertical Eye Height (`853.4 mV`) and horizontal Eye Width (`0.84 UI` at $\text{BER} \le 10^{-12}$) via Q-factor `erfc` tail extrapolation to automate Pass/Fail link margin validation.
- **Automated Verification & CI:** Structured as a modular validation engine (`nrz_validator.py`) verified via parametrized `PyTest` regression tests and `GitHub Actions` CI across healthy and degraded link profiles.


---

## Engineering Portfolio
For my detailed cross-disciplinary hardware reports, design verifications, and complete laboratory logs across Electrical, Optical, and Automation domains:
🔗 **[View My Full Electro-Optical & Hardware Portfolio (Google Docs)](https://docs.google.com/document/d/1Tb6pgupiTu2QQavw6dolYQGQl6Y3FALmsouG02qJByU/edit?usp=drive_link)**


---

## Contact & Logistics

- **Location:** Central District, Israel
- **Professional Profiles:** www.linkedin.com/in/genady-tabachnik | Email: genatab22@gmail.com
- **Availability:** Open to opportunities in System Validation, Quantum/Electro-Optical Engineering, and Lab Test Automation. Feel free to reach out via LinkedIn, Email, WhatsApp, or phone.
