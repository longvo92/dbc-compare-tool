# Changelog

Everything worth knowing about a new version, written for the people who use the tool.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Entries land
under `## [Unreleased]` as they are merged; cutting a release moves them under a version
heading with its date.

## [Unreleased]

### Fixed

- Empty baseline folders now make the comparison incomplete.
- Ignore Routed Messages keeps changes unique to a gateway copy, including changes whose original ECU Focus excludes.

## [1.1.0] - 2026-12-04

### Added

- **Ignore Routed Messages** (folder mode): hides the copy of a message that a gateway ECU receives in one DBC and sends again in another DBC of the folder, so a routed change is reported once. **Routing Pairs…** joins the node names one ECU has on each bus (e.g. `IVC_P` on PCAN with `IVC_D` on DiagCAN). Summary lists the pairs, the number of hidden routed messages and every routed copy found.

### Fixed

- **ECU Focus search** filters by node name. Letters of the `OLD`/`NEW` tags no longer match every row, and Enter in the search box no longer saves and closes the dialog.

### Changed

- Reopening **ECU Focus** or **ECU Pairing…** is faster: only DBC files whose content changed are read again.

## [1.0.0] - 2026-11-17

DBC Compare Tool is its own app again. Versions up to 0.8.0 shipped here, then the comparison
travelled inside CAN Toolbox for a while; this release brings it back as a single window that
does one job, with everything 2.0 added to it.

### Added

- **Compare two DBC files or two baseline folders** into an Excel report: added, removed, modified and renamed messages and signals, with OLD and NEW values for CAN ID, DLC, cycle time, signal layout, scaling, value tables and ECU Tx/Rx routing.
- **Pairing you can correct.** Files are paired by path and then by rename score; **Manual Pairing…** forces the pairs you want and marks OLD files as removed. **ECU Pairing…** pairs renamed nodes so a rename is not reported as a routing change.
- **ECU Focus** limits the report to the nodes you select, using routes from both baselines, so an ECU that gains or loses a Tx or Rx role still shows up.
- **A report in English or Vietnamese**, chosen independently of the interface language, and a **light or dark theme** that can follow Windows.
- Settings, including the two languages, the theme and the last baselines, are stored where DBC Compare Tool 0.8.0 kept them, so an older install carries over.

### Changed

- The report title is **DBC Comparison Report**.
- Settings moved into **Settings → Settings…**; the window itself only holds what a comparison needs.
