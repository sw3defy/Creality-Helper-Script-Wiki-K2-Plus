# Stock Reference Library

The device-specific library is a private, printer-local evidence store based on that printer's verified read-only ROM and selected native files. It preserves current calibration and runtime data; it is not a restoration image and must never be used to overwrite newer settings merely to match old hashes.

Historical SR.03 capture and SR.04A acceptance were reported for the development printer. Those records do not authorize a new capture, restoration, or access to a printer. Keep private device contents and identifiers out of public GitHub.

Core updates must preserve the approved reference byte-for-byte. Integrity validation compares documented native serialization separately from protected stock content and must fail closed on unknown changes.