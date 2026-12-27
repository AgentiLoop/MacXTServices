# MacXTServices

Standalone Swift package containing MacXT's `UserModeNetwork` library, for macOS 14
or later and Swift tools 6.0.

## SwiftPM integration

Repository: `https://github.com/AgentiLoop/MacXTServices.git`.
Use a pinned commit revision and the `UserModeNetwork` library product.
The initial publication is a single-commit `main` branch, not a versioned stable release.

## Build and test

This package has no package dependencies. No sibling MacXT checkouts are required.
Run `swift test -j 2` here, or `swift test -c release -j 2` for Release.
Consumers use the `UserModeNetwork` library product and module.

The network owns its frame queue and exposes frame input/output without importing
an Ethernet controller. MacXTCore supplies its conformance to the controller's
`NetworkAttachment` protocol. Applications using another controller can integrate
the public frame methods themselves.

## Origin and release status

At export, the module matched the updated embedded MacXTServices sources byte-for-byte.
`EXPORT.json` records their hashes and the MacXT source commit. The dependency
removal changed two source files and added an internal frame queue and regression
test; the queue's original provenance is retained in `PROVENANCE.json`.
The root `LICENSE` is an identical copy of the module's MIT license text; this
does not constitute a new provenance or rights determination.

**This is not certified clean-room or Previous-free.** Read
`UserModeNetwork/NOTICE.md`, `UserModeNetwork/PROVENANCE.json`, and the historical
`UserModeNetwork/CLEANROOM_II.md` together. Document names do not override their
explicit provenance qualifications. Historical `EXTRACTION.json` includes records
outside this module; use `EXPORT.json` for this snapshot's file inventory.

`Documentation/PREVIOUS_COMPARISON_SERVICES.md` preserves the bounded comparison
and unresolved findings. `Documentation/EMBEDDED_PACKAGE_HISTORY.md` preserves
the old package README, including historical benchmark notes about modules not
included here. Neither document certifies this standalone snapshot's tests.
See `RELEASE_STATUS.md` for its verification and remaining gates.