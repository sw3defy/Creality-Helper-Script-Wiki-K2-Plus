# Access to Web Interface — current status

The port requirements below describe the current Stock First architecture, not a released installation. The public installer remains disabled; do not change native networking or nginx manually.

| Service | Required address | Current evidence |
|---|---|---|
| Full Fluidd | `http://<printer-ip>:4408` | Reversible route implementation is offline tested; target installation and acceptance are pending. |
| Full Mainsail | `http://<printer-ip>:4409` | Required port; Option 04 dispatch fix is in core 0.3.8-dev. Physical install/acceptance is pending owner approval and live preflight. |
| Native Creality Moonraker | `http://<printer-ip>:7125` | Remains authoritative. |
| Native Fluidd | Original native route on 4408 when Full Fluidd is disabled/removed | No separate native Fluidd port is required. |

Creality Print must keep all original native communication paths. Camera integration is handled separately by Option 05. Do not alter native nginx, port 80 routing, Creality services, or printer configuration to match historical instructions below this project.
