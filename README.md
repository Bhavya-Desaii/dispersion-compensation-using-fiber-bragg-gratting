# Dispersion Compensation Using FBG (OptiSystem)

## Overview
This project demonstrates **chromatic dispersion compensation in an optical fiber link** using a **Fiber Bragg Grating (FBG)**, implemented and analyzed in **OptiSystem**.

The work is based on a reference research paper  
[**Dispersion Compensation by Using FBG and Low Pass Gaussian Filter**](https://ieeexplore.ieee.org/document/9118555).  
Initially, the system was implemented using the **same fiber and channel parameters** (fiber length, attenuation, and chromatic dispersion) as reported in the paper.  
Subsequently, selected **FBG and receiver-side parameters were modified** to improve overall system performance while keeping the physical link parameters unchanged.

---

## Reference-Based Implementation
The following parameters were kept identical to the reference paper:
- Fiber length  
- Fiber attenuation  
- Chromatic dispersion 
- Transmitter power
- Receiver sensitivity 

The baseline system includes dispersion compensation using an FBG and a receiver-side low-pass filter, modeled and simulated in OptiSystem.

---

## Improvements Introduced
After reproducing the reference implementation, the following controlled modifications were applied:

- **FBG Linear Chirp Parameter**  
  - Increased from **0.0001 µm** to **0.00015 µm**

- **FBG Apodization Profile**  
  - Tanh apodization value increased from **4** to **5**

- **Receiver Low-Pass Filter**  
  - Cut-off frequency set to **0.85 × sample rate**

All other fiber and system parameters were kept unchanged.

---

## Block Diagram
A high-level block diagram of the optical communication system is shown below:

![Block Diagram](images/fbg_block_diagram.png)
---

## Performance Comparison
The table below compares:
- values reported in the reference paper,
- values obtained after reproducing the reference design,
- and values obtained after applying the proposed improvements.

| Parameter | Reference Paper (Given Values) | Reference Paper (Personal Implementation) | This Work (With Improvement) |
|---------|--------------------------------|-------------------------------------------|------------------------------|
| **Method** | Without FBG / With FBG | Without FBG / With FBG | With Improvement |
| **Q-factor** | 11.4297 / 74.735 | 7.70697 / 50.9015 | **83.5994** |
| **Minimum BER** | – | 5.79532 × 10⁻¹⁵ / 0 | **0** |
| **Eye Height** | – | 0.0720383 / 0.0417412 | **0.0306165** |
| **Power Loss** | – | 0 / 4.66 dBm | **6.098 dBm** |

The results show a significant improvement in **Q-factor** and **BER performance** after tuning the FBG and receiver parameters, without altering the fiber/channel conditions.

---

## Note on OptiSystem License
The OptiSystem simulation file included in this repository was created using the **30-day free trial (evaluation version)** of OptiSystem.

- Shared strictly for **academic and educational purposes**
- Opening or modifying the `.osb` file requires a valid OptiSystem license
- No OptiSystem software components are redistributed

---

## Author
[Bhavya Desai](https://github.com/Bhavya-Desaii)
