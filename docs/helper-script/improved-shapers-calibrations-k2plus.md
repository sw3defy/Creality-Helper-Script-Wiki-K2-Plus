# A Better Input Calibration — K2 Plus (planned)

!!! warning "Not released or authorized for hardware execution"
    The offline 0.3.100-dev interface still contains Input Shaper Analysis. The installed printer remains on 0.3.99-dev / Recovery v96. A complete calibration macro is now an owner-approved requirement, not a verified feature. Public installation remains disabled. Do not execute historical calibration instructions while the motion safety hold remains in place.

## Intended workflow

The Helper Script will install one separately owned macro, `A_BETTER_INPUT_CALIBRATION`, for Fluidd and Mainsail. After the user's confirmation, it must verify readiness, preserve prior settings, use the actual K2 Plus native Klipper resonance configuration to measure both axes, validate both results and automatically save only the successful calibration parameters through the supported native mechanism. The required Klipper restart and successful persistence must be verified. No custom calibration algorithm or extra plugin is required by default.

Native Creality calibration, Moonraker, Klipper software and unrelated settings must remain intact. Do not override `AUTOTUNE_SHAPERS`, force a particular shaper, copy an axis result, or increase acceleration limits automatically. Native compatibility, macro registration, saving scope and physical motion authorization remain prerequisites. Failure or incomplete calibration must not save invalid results.

## Additional macro review

Research existing native and community macros for genuine improvements, including resonance/belt diagnostics, calibration, maintenance and usability. Compare against the recorded native inventory, reject duplication and unsafe overrides, and seek owner approval before adding any option. No additional macros have been accepted or installed by this announcement.

## References and history

- [Official Klipper resonance measurement](https://www.klipper3d.org/Measuring_Resonances.html)
- [Klipper command templates](https://www.klipper3d.org/Command_Templates.html)
- [Fluidd macro documentation](https://docs.fluidd.xyz/features/macros/)
- [Mainsail macro prompts](https://docs.mainsail.xyz/overview/features/macro-prompts)
- [Guilouz calibration reference](https://guilouz.github.io/Creality-Helper-Script-Wiki/helper-script/improved-shapers-calibrations/)
- [Historical analysis-only guide (not installation instructions)](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus/blob/5f4aab4f9ba6088149fafda1bfed0ac87d06eb0e/docs/helper-script/improved-shapers-calibrations-k2plus.md)
- [Current interface and acceptance plan](interface.md)
