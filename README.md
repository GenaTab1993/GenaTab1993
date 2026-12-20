# Hi, I'm Genady Tabachnik

I am a **Physics & Mathematics Graduate (B.Sc.) and Hardware Integration & Test Specialist**. I focus on system validation, hardware test automation, high-speed signal integrity & telemetry diagnostics, and electro-optical verification testing.

## Technical Skills

- **Embedded Linux & Hardware Bring-Up:** Register-level `I2C` driver development, Linux `sysfs` thermal/power diagnostics (`vcgencmd`, `dmesg`, `ethtool`, `ipmitool`), Allan Deviation noise-floor analysis, and Hardware Abstraction Layers (`HAL`).

- **Automation, Testing & Instrumentation:** Automated Regression Testing (`PyTest`), CI/CD Pipelines (`GitHub Actions`), Multi-threading script development, hardware device synchronization, safety loop integration, SCPI Protocol, PyVISA, GPIB, LAN, RS-232, UART, I2C, SPI.
- **Data Analysis, Signal Processing, Quantum & ML:** Pandas DataFrames, NumPy, SciPy (curve fitting, digital filtering, and statistical BER/error estimation), PyTorch, Qiskit (Aer & calibrated 127-qubit noise models), SymPy, Spectral Analysis (Real FFT), Signal Integrity (Eye Diagram, Jitter & Bathtub margin analysis), Anomaly Detection (MAD/Z-Score), Regex log parsing, and Matplotlib visualization.
- **Design & Simulation:** Ansys Zemax OpticStudio (Sequential Mode, lens optimization, OPD fans), LTspice (analog circuit simulation and transient analysis).
- **Lab Operations:** Cleanroom and ESD-sensitive environments, precision mechanical alignment, Acceptance Test Procedures (ATP), and root-cause failure analysis.

---


## Key Projects

### 🔗 [Quantum Metrology & Optical Control Studio (v1.0.2)](https://github.com/GenaTab1993/quantum-metrology-open-systems)

*An independent Python, Qiskit, and PyTorch simulation framework and standalone portable Windows desktop application (`Apache-2.0` | `Zenodo DOI: 10.5281/zenodo.24833205`) analyzing open-system Quantum Fisher Information, thermal decoherence, and real-time optical phase stabilization.*

- **Generalized Mixed-State QFI & Formal Verification:** Developed a spectral Lyapunov solver utilizing the Symmetric Logarithmic Derivative (SLD) alongside automated `SymPy` symbolic checks verifying Schrödinger–Heisenberg invariance and Kraus-adjoint duality to machine precision ($10^{-15}$).
- **Hardware-Driven Thermal Decoherence & 127-Qubit Benchmarking:** Extended the simulation with `Qiskit` to evaluate entangled Bell-state phase drift and Decoherence-Free Subspace (`DFS`) encoding on IBM's calibrated 127-qubit backend (`FakeBrisbane`) driven by live benchtop `BME280` temperature telemetry.
- **Closed-Loop Optical Bench Digital Twin & Neural Control:** Built a real-time 650 nm Michelson interferometer digital twin combining scale-invariant differential `PyTorch` phase-drift prediction, synchronous lock-in demodulation, and modulo - $2\pi$ actuator flyback control.
- **Interactive Desktop Studio & Architecture Advisor (`v1.0.2`):** Packaged the complete suite into a zero-dependency portable Windows executable (`gui_app.py`) evaluating 6 physical link parameters to map Classical SQL, Passive DFS, and Active Hybrid Control regimes on a live 2D phase diagram.

### 🔗 [HIL Optical Phase Stabilizer (Raspberry Pi 3B+)](https://github.com/GenaTab1993/hil-optical-phase-stabilizer)

*Hardware-in-the-Loop (HIL) 20 Hz closed-loop phase stabilization bench on Raspberry Pi 3B+ driven by live Bosch BME280 `I2C` telemetry and filtered `20 kHz` PWM actuation.*

- **Hardware Bring-Up & Unloaded RC Stage:** Interfaced a Bosch BME280 (`0x77`, chip ID `0x60`) via a SparkFun Qwiic SHIM and register-level `smbus2` driver (`hil_phase_stabilizer.py`). Drove a `20 kHz` `pigpio` hardware PWM output (with automatic `gpiozero` `2 kHz` fallback) into a parallel split node: an unloaded RC filter ($1\text{ k}\Omega$ + $10\ \mu\text{F}$, $f_c \approx 15.9\text{ Hz}$) and a separate $330\ \Omega$ PZT activity LED branch, paired with a `GPIO 23` lock indicator.
- **20 Hz PI Loop & Optical Drift Model:** Combined live temperature and barometric pressure readings with a $650\text{ nm}$ simplified Edlén air-index model, mount expansion ($\alpha = 1.6\times 10^{-5}/^\circ\text{C}$), and $0.4\text{ Hz}$ micro-vibration in a monotonic-clock PI controller ($K_p = 0.65$, $K_i = 4.50$, anti-windup clamp $\pm 25.0$) executing modulo-$2\pi$ sawtooth wraps every $\sim 0.49^\circ\text{C}$ across $0\text{–}3.3\text{ V}$.
- **Recorded Bench Validation:** Logged raw 20 Hz telemetry in `data/hil_telemetry_log.csv` (750 samples, `37.45 s`: **99.87%** `LOCKED` within $\pm 0.12\text{ rad}$ / $\sim\lambda/52$, `0.0168 rad RMS`, 0 wraps) and `data/thermal_step_log.csv` (801 samples, `40.00 s`, $\Delta T$ up to `+0.3553 °C`: 2 clean sawtooth wraps at `11.65 s` and `20.55 s`, **86.52%** `LOCKED`, `0.0364 rad RMS` while locked), visualized with `plot_hil_telemetry.py`.

### 🔗 [Capstone System Integration & Monte Carlo ATP Validator](https://github.com/GenaTab1993/capstone-atp-validation)
*End-to-end free-space optical communication link model and 5,000-trial Monte Carlo Acceptance Test Procedure (ATP) validation suite bridging Ansys Zemax OpticStudio, LTspice, and live Raspberry Pi BME280 telemetry.*

- **3D Sequential Ray Tracing & Zemax Tolerance Replay:** Engineered a standalone vector Snell's law ray tracer (`ee_raytrace.py`) and Monte Carlo tolerance replay engine (`ee_tolerance.py`) evaluating Encircled Energy ($\ge 98\%$) on a PIN photodiode and deriving mechanical pointing budgets ($\le 0.11^\circ/\text{axis}$) for $\ge 95\%$ assembly yield.
- **SPICE-Calibrated TIA Bandwidth & Yield Modeling:** Coupled LTspice transient/AC simulations of a damped MOSFET laser driver and dual-supply LT1818 TIA ($C_f = 1.5\text{ pF}$, $80\text{ dB}\Omega$ gain) with an empirically calibrated bandwidth model ($12.57\text{–}12.68\text{ MHz}$), resolving a conservative textbook single-pole underestimate ($92.3\% \rightarrow 100\%$ ATP yield).
- **Hardware-Anchored Telemetry & Automated CI:** Grounded optical and thermal models in live environmental measurements from a Raspberry Pi 3B+ and Bosch BME280 sensor, backed by automated `PyTest` regression suites and `GitHub Actions` CI workflows (`validator.py`, `compare_designs.py`).

### 🔗 [End-to-End Electro-Optical Transceiver Cosimulation](https://github.com/GenaTab1993/ltspice-electro-optical-transceiver)
*End-to-end electro-optical transceiver cosimulation linking circuit models, optical channels, and environmental telemetry.*

- **Circuit & Link Modeling:** Simulated an optical link combining laser driving, photodetector, and TIA modeling.
- **Environmental Anchoring:** Integrated optical and circuit models with live temperature and pressure sensor data.
- **Automated Analysis:** Utilized Python pipelines to extract transient response metrics and verify timing budgets.

### 🔗 [Optical Manufacturing Tolerancing & Monte Carlo Yield Analyzer](https://github.com/GenaTab1993/zemax-optical-tolerancing-monte-carlo)
*Manufacturing tolerance allocation and Monte Carlo yield analysis for a multi-element imaging lens assembly.*

- **Tolerancing & Monte Carlo:** Defined surface, thickness, and tilt tolerances to model optical variations across simulated production runs.
- **Yield Analytics:** Developed Python scripts to process Monte Carlo outputs and identify key tolerance drivers.
- **System Integration:** Exported alignment error distributions for downstream validation and link budget integration.

### 🔗 [BME280 Live Telemetry & Hardware-in-the-Loop (HIL) Validator](https://github.com/GenaTab1993/bme280-telemetry-validator)
*Bare-metal register-level `I2C` driver, real-time 1 Hz web dashboard, and Linux system health validator on Raspberry Pi 3B+.*

- **Register-Level Silicon Bring-Up:** Engineered a standalone Python `I2C` driver from scratch without third-party wrappers, verifying chip signature (`0x60`) and extracting 26-byte factory NVM calibration coefficients.
- **Live Telemetry & Thermal Metrology:** Built a zero-dependency 1 Hz HTTP dashboard and Linux `sysfs`/`vcgencmd` monitor characterizing ambient drift (`-0.0605 °C/min`) and noise floor via Allan Deviation (`0.0041 °C` at `tau=1s`).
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
