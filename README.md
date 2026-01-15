# Design-and-Analysis-of-an-Analog-AM-Modulator-and-Envelope-Detector-Circuit
Designed and analyzed an analog amplitude modulation (AM) system using diode-based modulator and envelope detector circuits. Performed component-level design and studied distortion, bandwidth, and noise effects, with MATLAB used for signal visualization and performance validation.
📘 Project Overview

This project focuses on the design, simulation, and analysis of an analog Amplitude Modulation (AM) communication system using discrete analog electronic components. The main objective is to understand how non-linear devices (diodes) and RC networks are used to implement AM modulation and envelope detection in practical hardware systems. MATLAB is used as a supporting tool to visualize signals and validate circuit behavior.

🎯 Objectives

Design a diode-based AM modulator circuit

Design an envelope detector (diode + RC filter) for AM demodulation

Analyze the effect of modulation index, RC time constant, and noise

Study distortion and bandwidth limitations of practical analog circuits

Verify circuit performance using MATLAB time- and frequency-domain analysis

🧩 System Description
1️⃣ Message and Carrier Signals

Message signal: Low-frequency sinusoidal signal

Carrier signal: High-frequency sinusoidal signal

Proper frequency separation is maintained to satisfy AM requirements

MATLAB is used to generate and visualize these signals before circuit-level implementation.

2️⃣ Analog AM Modulator Circuit

Implemented using diode non-linearity

The message signal controls the amplitude of the carrier

Key design aspects:

Biasing of the diode

Modulation index control

Minimization of harmonic distortion

The modulator output shows amplitude variations corresponding to the message signal envelope.

3️⃣ Envelope Detector (AM Demodulator)

Implemented using:

Diode

RC low-pass filter

Design condition:

1
𝑓
𝑐
≪
𝑅
𝐶
≪
1
𝑓
𝑚
f
c
	​

1
	​

≪RC≪
f
m
	​

1
	​


where 
𝑓
𝑐
f
c
	​

 is carrier frequency and 
𝑓
𝑚
f
m
	​

 is message frequency.

The RC time constant is chosen to:

Track the envelope accurately

Suppress carrier frequency components

Minimize ripple and distortion

4️⃣ Noise and Distortion Analysis

Noise is introduced in MATLAB to model practical channel effects

Performance is evaluated by:

Observing envelope distortion

Measuring Signal-to-Noise Ratio (SNR)

Comparing ideal vs practical demodulated signals

🧪 MATLAB-Based Verification

MATLAB is used to:

Plot time-domain waveforms

Perform FFT-based frequency analysis

Compare theoretical AM waveforms with circuit outputs

Analyze the effect of component variation on signal quality

This helps bridge theoretical AM concepts with real analog circuit behavior.

📊 Key Observations

Diode non-linearity enables AM generation but introduces harmonic distortion

Envelope detector performance is highly sensitive to RC values

Over-modulation leads to envelope distortion and demodulation errors

Practical circuits show clear deviation from ideal mathematical models

🧠 Concepts Covered

Analog modulation techniques

Diode characteristics and non-linearity

RC filter design

Bandwidth and distortion analysis

Time and frequency-domain signal analysis
