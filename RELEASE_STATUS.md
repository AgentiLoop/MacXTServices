# Standalone package verification

## Dependency independence — verified

MacXTServices has no package dependencies. Its network owns an internal frame
queue; MacXTCore supplies the Ethernet protocol conformance. Neither Chips nor
Host is needed to build or test this package. The embedded and standalone module
files match, with hashes recorded in `EXPORT.json`.

Verification after the dependency removal:

- Embedded package: exit 0, 37 reported tests, 4.092 seconds.
- Fresh isolated copy, with no sibling packages or copied build cache:
  `swift package show-dependencies --format json` returned an empty dependency list.
- Isolated Debug: exit 0, 37 reported tests, 3.972 seconds.
- Isolated Release: exit 0, 37 reported tests, 1.047 seconds.
- Both isolated runs skipped five opt-in benchmarks. Skips are not verified coverage.
- New frame-queue regression passed in both configurations, covering capacity,
  wraparound/FIFO, counters, retained frames, and reentrant arrival notifications.
- MacXT root integration: exit 0, 500 reported tests in 14 suites, 52.464 seconds.
- Root product build passed with the protocol conformance in Core.
- Tests ran serially after checking for other active test processes.

Logs: `/tmp/services-independent-embedded-tests.log`,
`/tmp/services-independent-isolated-debug.log`,
`/tmp/services-independent-isolated-release.log`,
`/tmp/services-independent-root-tests.log`, and
`/tmp/services-independent-core-build.log`.

## Provenance and remaining release qualifications

The frame queue was adapted from MacXTChips' MIT-licensed FrameLine implementation;
its original provenance is retained in the module's `PROVENANCE.json`. Existing
license and clean-room qualifications remain unchanged. Removing a dependency does
not establish that this library is Previous-free.

The preserved comparison report documents unresolved protocol/interoperability
findings. Those were not changed by this dependency fix. Actual guest boots and
live-network behavior were not validated in this pass; configured test skips are
not passes for those scenarios.

The dependency-removal verification pass did not create a remote repository,
release tag, push, or publication. Initial publication uses a single-commit `main`
branch containing these verified files; no stable-release guarantee is implied.
The previous sibling-dependency publication blocker is resolved; provenance and
unresolved protocol findings must not be represented as resolved.


## Pre2 resolver follow-up — verified

Resolver selection now follows `../MacXT_pre2/Sources/NeXTNetwork/VirtualNetwork.swift:289–314`:
read the first IPv4 nameserver when needed, preserve explicit overrides, reuse an
unchanged route and replace a changed endpoint. No resolver means no forwarded
request, not an automatic public-server fallback. IPv4 parsing additionally rejects
malformed component counts. Existing network addresses and independent packaging remain.

`ResolverTests.swift` checks parser selection, changing/missing resolvers, route
reuse/replacement and explicit overrides using injected resolver values and loopback
endpoints. No host DNS settings were changed; no live network-switch test is claimed.

- Embedded package: 40 reported tests, exit 0, 3.986 seconds.
- Fresh isolated package: empty dependency graph; Debug 40 reported tests in
  3.981 seconds, Release 40 in 1.037 seconds, both exit 0. Five opt-in benchmarks
  skipped in each configuration.
- Root integration: 500 reported tests in 14 suites, exit 0, 51.171 seconds.
- Logs: `/tmp/services-pre2-dns-tests.log`, `/tmp/services-pre2-dns-root.log`,
  `/tmp/services-pre2-dns-isolated-debug.log`, `/tmp/services-pre2-dns-isolated-release.log`.

This supersedes the earlier deferred resolver finding and earlier test counts,
not the other separately recorded protocol/interoperability follow-ups.
