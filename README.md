# Pacemaker: Embedded Firmware (Simulink) + Device Controller-Monitor (Python)

Software for a dual-chamber cardiac pacemaker running on real pacemaker hardware. The firmware was modelled in **MATLAB Simulink/Stateflow** and deployed to the board. A **Python desktop app** (the Device Controller-Monitor, or DCM) programs the pacing parameters over serial and streams live electrograms back from the device.

<!-- TODO: add team members / course here -->

<p align="center">
  <img src="images/pacemaker-hardware.jpg" width="360" alt="Pacemaker hardware">
</p>

## Features

- **8 pacing modes:** AOO, VOO, AAI, VVI, and the rate-adaptive AOOR, VOOR, AAIR and VVIR
- **Rate-adaptive pacing:** pacing rate rises and falls with the user's physical activity
- **Atrial and ventricular sensing and pacing**, with programmable amplitudes, pulse widths, refractory periods and rate limits
- **DCM desktop app:** user login, device detection, per-mode parameter entry, and live atrial and ventricular electrogram plots

## Firmware (Simulink / Stateflow)

The pacing logic is a Stateflow state machine. Each pacing mode is its own state, and the parameters received from the DCM over serial select which mode runs.

<p align="center">
  <img src="images/stateflow-mode-logic.png" width="48%" alt="Stateflow mode logic">
  <img src="images/simulink-top-level.png" width="48%" alt="Simulink top-level model">
</p>

Atrial and ventricular signals during rate-adaptive pacing:

<p align="center">
  <img src="images/rate-adaptive-pacing.png" width="600" alt="Rate-adaptive pacing test">
</p>

## Device Controller-Monitor (Python)

A Tkinter app that talks to the pacemaker over a serial link. It handles user accounts, detects the device, and saves the parameters for each mode. It plots real-time electrograms with Matplotlib.

<p align="center">
  <img src="images/dcm-mode-select.png" width="360" alt="DCM pacing mode selection screen">
</p>
<p align="center">
  <img src="images/dcm-egrams.png" width="700" alt="Live ventricular and atrial electrograms">
</p>

**Stack:** Python, Tkinter, PySerial, Matplotlib · MATLAB Simulink & Stateflow

## Source code

This was a team course project that the course runs again each year, so the source code isn't public. I'm happy to walk through the design in more detail on request.
