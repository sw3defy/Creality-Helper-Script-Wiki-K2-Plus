# Revert to Stock and Complete Uninstall

Every feature must remain reversible and include a tested recovery path independent of optional frontends and Moonraker add-ons.

- **Revert to Stock** disables Helper Script additions and restores native operation while preserving current calibration, CFS, network settings, databases, print history and user files.
- **Complete Uninstall** is available only after verified native recovery and removes positively identified Helper Script-owned components and startup resources. It must preserve the Stock Reference Library and unknown files.

Recovery requires an idle/safe-state predicate, a serialized journaled transaction, exact ownership verification, native service checks and post-recovery integrity checks. It must not restore stale configuration, reset the printer, reflash firmware, or claim success when checks fail.

Historical SR.03/SR.04 physical results are not a substitute for testing the current recovery implementation. Public installation and physical recovery are not authorized by this page.