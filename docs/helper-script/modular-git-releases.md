# Modular Git releases

## Modular Git migration - 19 December 2026

Core 0.3.85-dev / recovery v88 is a development candidate. Core 0.3.84-dev / recovery v87 remains installed. Option 27 manages separately versioned feature releases. Public installation remains disabled.

[Architecture and migration](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/02351fdf6043a6887f4558a1e2f35d87d2194f8f/docs/modular-git-architecture.md) | [Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.85-dev) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50543391821)

Earlier instructions and measurements below are historical.

## Manage releases

Use Option 27 to check core and individual feature releases. Installing feature release code preserves running services and settings. Apply it through the feature's Update or Repair action. Removing release code leaves installed services and private data intact.

Core updates use an isolated Git fetch when available and a verified archive otherwise. Options 31 and 32 retain the separate stock-mode and complete-uninstall recovery paths. Physical migration and performance acceptance require separate authorization.
