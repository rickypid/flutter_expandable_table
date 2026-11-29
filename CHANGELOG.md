# Flutter Expandable Table

## [2.4.0] - 2026-11-29
#### [@rickypid](https://github.com/rickypid)
- Migrated from `package:flutter/material.dart` (deprecated since Flutter 3.47) to `package:material_ui`
- Raised minimum SDK to Dart 3.13 / Flutter 3.47
- Updated dependencies (`flutter_scroll_shadow` ^1.3.0, `flutter_lints` ^6.0.0)
- CI now also runs on the minimum supported Flutter version (3.47.0)
- Added "Powered by InsideApp" footer to the README

## [2.3.0] - 2026-10-29
#### [@riccardocucia](https://github.com/riccardocucia)
- Improved performance with many rows: collapsed rows and columns are no longer laid out, flattened rows/headers are cached in the controller and cells no longer rebuild on every controller change.
- Expand/collapse animations are now driven by two shared animations instead of one per cell; cell content is clipped instead of squeezed while animating.
- Fixed header/body horizontal misalignment after collapsing columns while scrolled to the end (the 2.2.0 fix was incomplete): header and body now share a single horizontal scroll view.
- Fixed `ExpandableTableRow.rowsCount` counting only visible nested rows.
- Fixed crash with empty `headers` or `rows` when `expanded` is `false`.
- `allRows`, `allHeaders`, `visibleRows` and `visibleHeaders` now return unmodifiable lists.
- Removed internal `AnimatedCollapse` widget.
- Aligned GitHub Actions (CI, pub.dev publishing on tag, Dependabot) and added issue/PR templates.

## [2.2.0] - 2026-05-24
#### [@riccardocucia](https://github.com/riccardocucia)
- Improved performance with large datasets by adopting `ListView.builder` for lazy row rendering.
- Fixed body/header horizontal scroll desync when collapsing columns after scrolling right.
- Added `AnimatedCollapse` to avoid rendering hidden cell content after collapse animation completes.
- Updated dependencies.

## [2.1.0] - 2024-07-03
#### [@RichiB20](https://github.com/RichiB20)
- Fixed vertical Scrollbar and added horizontal Scrollbar.
- Added `trackVisibilityScrollbar`,`thumbVisibilityScrollbar` and `expanded` parameters.
- Fixed table size.

## [2.0.1] - 2023-09-04
#### [@rickypid](https://github.com/rickypid)
- Update flutter_scroll_shadow dependency, add GitHub Actions.

## [2.0.0] - 2023-06-01
#### [@rickypid](https://github.com/rickypid)
- Release 2.0.0, improved documentation and tests.

## [2.0.0-beta.2] - 2023-05-19
#### [@rickypid](https://github.com/rickypid)
- Release 2.0.0, improved functionality and structure.

## [2.0.0-beta.1] - 2023-05-13
#### [@rickypid](https://github.com/rickypid)
- Release 2.0.0, improved functionality and structure.

## [1.1.1] - 2022-06-07
#### [@allato](https://github.com/allato)
- Format code.

## [1.1.0] - 2022-06-07
#### [@RichiB20](https://github.com/RichiB20)
- implemented property `visibleScrollbar`.

## [1.0.2] - 2022-02-03
#### [@rickypid](https://github.com/rickypid)
- Remove unnecessary imports and unnecessary null check, upgraded dependency.

## [1.0.1] - 2022-01-25
#### [@rickypid](https://github.com/rickypid)
- Improved documentations.

## [1.0.0] - 2021-07-23
#### [@rickypid](https://github.com/rickypid)
- Stable release.

## [0.0.2-alpha] - 2021-07-20
#### [@rickypid](https://github.com/rickypid)
- Change README.md.

## [0.0.1-alpha] - 2021-07-20
#### [@rickypid](https://github.com/rickypid)
- Initial release.