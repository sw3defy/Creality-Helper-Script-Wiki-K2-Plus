# Advanced Klipper Macros

## Current status — 24 December 2026

**Option 07.** Advanced Macros 1.1.1 is selected and both registrations are installed. `RESONANCE_GRAPHS` and `COMPARE_BED_MESH` remain absent from live Klipper. Safe discovery and use are pending. [Native startup guidance](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/native-startup-activation.md).

[Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md). Public installation remains disabled.
---

Earlier notes

Visible Option 07 contains two independently managed registrations. Both are
available to Fluidd and Mainsail through native Klipper macro discovery after a
separately authorized native reload. Installation checks for conflicting names
and uses the shared calibration registration, backup and recovery mechanism.
The menu can show results, remove a registration or recover an interrupted
operation. Updating a registered macro removes its exact old registration;
verify the separate reload before installing the selected revision.

## Resonance Graphs

Run `RESONANCE_GRAPHS` for the latest retained measurement or
`RESONANCE_GRAPHS INDEX=<number>` for a listed calibration. A successful
authorized A Better Input Calibration retains the normalized X/Y spectra when
available. Earlier calibrations without spectra cannot be graphed. The command
reports separate SVG paths under the Moonraker config file endpoint, with
frequency response, peak labels and selected shaper values. No new sweep or
setting change occurs. Generated graphs and calibration history are retained
when the registration is removed.

## Bed Mesh Comparison

Run `COMPARE_BED_MESH` to list saved native profiles, then
`COMPARE_BED_MESH A=<number> B=<number>`. The command compares B minus A at
matching coordinates and reports extrema, locations, variation and RMS in
millimetres. The detailed points are saved as a private JSON result. Profiles
must expose matching native dimensions, bounds and mesh parameters. Missing or
incompatible data stops the command. No probing, profile loading or active
mesh changes occur.

These are source-implemented commands. Native registration, frontend discovery,
data shape and result access require controlled physical acceptance.
