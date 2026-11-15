# AHCI.R4D

`AHCI.R4D` is an independent R4OS driver implemented in Zig.

## Package

- Version: `0.2.8`
- Image target: `/R4OS/DRIVERS/AHCI.R4D`
- Image scope: `slim`
- Canonical project manifest: `module.R4MF`

The manifest is the single source of truth for the artifact, imports, image
target, and package metadata.

AHCI.R4D is the canonical AHCI storage owner. It identifies every
supported SATA disk, derives capacity, logical sector size, transfer limits,
NCQ support and queue depth from the HBA/drive intersection, and registers a
version-2 asynchronous block backend. Up to 16 generation-owned command tags
and 64 PRDT entries per request are supported. Non-NCQ devices retain a safe
depth-one path, and missing IRQ routing retains bounded polling. MSI/INTx is
configured only during driver initialization; HBA interrupt sources remain
masked during the synchronous pre-LAPIC boot path and are armed by the first
asynchronous runtime request. Deferred completion work is finite per pass.
With interrupts armed, an unchanged active request creates no successor.
An event generation preserves IRQ, submit and cancel handoffs during a drain.
Without an IRQ route, finite polling passes wait one tick between runs. A
missed IRQ or full work queue falls back through the block owner's published
finite request timeout and task-context cancellation/recovery path.
PxCI and PxSACT are authoritative; a non-zero PRDBC must match the complete
transfer, while zero is accepted as unreported for compatible NCQ HBAs.

Synchronous callbacks check completion again before sleeping and allow at
most 16 additional polling passes with `pause`. This per-request budget is
never replenished; exhaustion falls back to the original one-tick waits.
It changes neither the I/O deadline nor completion/DMA ownership and leaves
the asynchronous path unchanged.

Timeout, cancellation, Error-FIS and link failures close admission before a
port reset. A successful reset re-identifies the same disk before reopening;
otherwise controller recovery is entered. Once software preparation has ended,
a stuck port engine can still escalate to HBA reset. Every port must confirm
quiescence after a successful reset before old mappings are released. The
backend remains closed on identity or quiescence uncertainty. Synchronous
callbacks use a shared private transfer buffer: returning after failed recovery
releases the caller reference while unconfirmed DMA retains its device reference.

Initial discovery follows the hardware ordering required after an HBA reset:
each implemented port is stopped and receives valid command-list/FIS bases,
then FIS reception and `POD`/`SUD` are enabled while the command engine remains
stopped. The driver waits for link presence and task-file readiness before it
starts command processing and issues IDENTIFY. This keeps real disks behind a
staggered-spin-up port from being discarded by a premature link-state check.

## Build

On Windows:

    Build.bat

On Linux or macOS:

    ./Build.sh

Run the deterministic IDENTIFY, queue, FIS, PRDT and recovery-state tests with:

    ./Build.sh test

The build starters resolve the current local R4OS dependency checkouts through
`Settings.R4S`. The URL and hash entries in `build.zig.zon` record the
last verified standalone dependency identities; workspace builds use the
mapped local checkouts.

## Documentation

Detailed German technical notes from the migration are preserved in
`DOCUMENTATION.de.txt`. Source-transfer provenance is recorded in
`PROVENANCE.txt`.

## License

Original R4OS material is licensed under Apache License 2.0. See `LICENSE`
and `NOTICE`. Any repository-specific external material is documented in
`THIRD_PARTY_NOTICES.md`.
