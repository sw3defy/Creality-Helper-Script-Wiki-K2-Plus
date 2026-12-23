# A Better Input Calibration

## Current status

Input Shapers 2.2.0 is selected. Native registration, reload and physical calibration remain separately authorized. Home-Z stays held. [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v107-remaining-acceptance.md)

---

Earlier notes

Option 06 in the [0.3.102-dev candidate](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.102-dev) provides a separately owned calibration coordinator. It is an offline candidate and has not been installed or physically validated. The Home-Z safety hold remains active.

## Workflow

The shared `A_BETTER_INPUT_CALIBRATION` macro presents a confirmation in Fluidd and Mainsail. After all live safety checks and explicit confirmation, the coordinator uses native Klipper resonance measurement and fitting for independent X and Y results. It validates both axes before saving the four input-shaper type and frequency settings. It does not call the global native save, home the printer or increase acceleration limits.

The scoped transaction preserves unrelated configuration, records prior values, checks for conflicts and retains independent recovery. Option 06 offers installation/update, result history, restoration of previous settings and removal. Removal retains successful calibration settings and history. Registration and native reload require separate authorization.

## Safety and acceptance

The motion-clearance record must be established separately after the Home-Z issue is resolved. Unsupported native builds, unknown state and conflicting configuration block execution. Native registration, reload and physical calibration each require separate approval. The offline checks do not establish native runtime, frontend prompt or physical motion compatibility.

Read the [implementation and recovery procedure](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/4ee3b82f9f6651e9d03c13e397a38cee8ffb2145/docs/input-calibration-design.md), [macro source](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/4ee3b82f9f6651e9d03c13e397a38cee8ffb2145/scripts/stock-first-input-calibration.py) and [interface preview](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/4ee3b82f9f6651e9d03c13e397a38cee8ffb2145/docs/calibration-interface-preview.html).
