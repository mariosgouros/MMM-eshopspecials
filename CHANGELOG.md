# Changelog

All notable changes to MMM-eshopspecials are documented in this file.

## [1.3.0]

### Added
- `showQR` option (default `false`). When enabled, a QR code linking to the product page of the current offer is displayed below the description.
- The product page link is read automatically from the link wrapped around the product image on eshopspecials.gr.
- `qrcode` dependency, used to generate the QR code locally on the device. Run `npm install` inside the module folder after updating.

### Notes
- If the `qrcode` package is not installed, the module keeps working and simply does not show the QR code. A warning is written to the log.

## [1.2.0]

### Changed
- The module now refreshes automatically once a day at 12:05 Europe/Athens, when the new daily offer is available, regardless of the timezone set in MagicMirror or on the host system.
- The offer is also fetched once when MagicMirror starts.

### Removed
- The `updateInterval` option. It is no longer needed and should be removed from `config.js`.

### Fixed
- Module staying on "Loading e-shop Special..." because the helper sent the offer before the front-end was ready to receive it. The front-end now requests the first fetch itself.
- Daily refresh being skipped when the same day of the month came around again, caused by tracking only the day number. The full date is now used.
- Module showing the previous day's offer after the scheduled refresh, caused by fetching at exactly 12:00 before the site had updated. The fetch now happens at 12:05.

## [1.1.0]

### Added
- `iconv-lite` dependency to decode the ISO-8859-7 (Greek) encoding used by eshopspecials.gr. Run `npm install` inside the module folder after updating.

### Fixed
- Greek characters in the title and description being displayed as `?????`.
- Price and description not being displayed. They are now read using the exact HTML elements of the page.

### Changed
- Removed the "E-SHOP SPECIAL" header row so the image sits at the top of the module.
- Product title is displayed in normal font weight and at a smaller size (`0.85em`).

## [1.0.0]

### Added
- Initial release.
- Displays the daily special offer from eshopspecials.gr: product image, title, price and description.
- Options `showImage`, `showPrice`, `showDescription`, `maxDescriptionLength` and `imageMaxWidth`.
- Periodic refresh controlled by the `updateInterval` option.
