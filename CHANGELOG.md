# Unreleased

- **Breaking**: migrated from `package:flutter/material.dart` (deprecated in Flutter 3.50) to `material_ui`. Requires
  Flutter 3.47 / Dart 3.13 or newer, and the app must use `material_ui` as well.

# 0.3.0

- Responsive layout: below `mobileLayoutBreakpoint` (default 550px) the picker shows a single month and the quick
  ranges as a dropdown (label set with `quickDateRangesDropdownLabel`). This changes the default layout on narrow
  screens; set `mobileLayoutBreakpoint: 0` to keep the previous one. Thanks to **_@mauriziopinotti_** (#42).
- New option `allowBackwardsDaySelection` (default `true`) to prevent selecting a range backwards, thanks to
  **_@mauriziopinotti_** (#41).
- Bug Fix: with `maximumDateRangeLength: 1`, a single tap now selects the day, thanks to **_@mauriziopinotti_** (#40)
  and **_@Osama-Al-Fawaz_**.
- Bug Fix: `minimumDateRangeLength` / `maximumDateRangeLength` are now enforced when picking the end date before the
  start date, reported by **_@JDongKhan_** (#36).
- Lint fixes.

# 0.2.1

- Adding the ability to specify a labelBuilder to the DateRangeField and DateRangeFormField.
- Adding support for dateFormat to the DateRangeField and DateRangeFormField.
- Improving the documentation for DateRangeField and DateRangeFormField.

# 0.2.0

- Bug Fix: #24. Added support for passing custom footer without relying on `showDateRangePicker` method inside the
  `DateRangeField`/`DateRangeFormField`, thanks to **_@sewakghali_**.
- Adding support for different days length and start of week, thanks to **_@marcel-ploch-coodoo_** and *
  *_@mauriziopinotti_**.
- Adding showDateRangePickerModalDialog to display a centered modal dialog for date range selection, thanks to *
  *_@sewakghali_**.
- Bug Fix: #21. User can now first pick end date before start date, thanks to **_@rt234cw_**.
- Bug Fix: #28. Fixed problem with selectable date and timezones, thanks to **_@marcel-ploch-coodoo_**
- Removing upper limit for intl.
- Bug Fix #26. Days name now follow the locale of the app
-

# 0.1.1

- Bumping intl version (0.18 - 0.20.0)

# 0.1.0

- Making the package compatible with Dart 3.3.3
- Fixing border radius for quick period selector.

## 0.0.14

* Fixing weekdays alignment, thanks to **_mphash_**.

## 0.0.13

* Adding contains method to the DateRange class.

## 0.0.12

* Solving an issue with the quick period selection

## 0.0.11

* Focus on the first date when a quick period is selected

## 0.0.10

* Adding the ability to specify a null quick period selection
* Adding a duration property to the quick period.
* Adding missing documentation for quick period

## 0.0.9

* Removing BouncingScrollPhysics for the quick period selection

## 0.0.8

* Adding missing documentation

## 0.0.7

* Removing useless images from the README.md file

## 0.0.6

* Adding field and form field to the package
* Adding showDateRangePicker to the package

## 0.0.5

* Allowing to specify disabled dates
* Allowing to specify a minimum and a maximum dateRange
* Fixing an issue with today's date which was incorrectly detected.

## 0.0.4

* Updating README.md with image.

## 0.0.3

* Updating README.md

## 0.0.2

* Renaming export file to match package name

## 0.0.1

* Initial release.
