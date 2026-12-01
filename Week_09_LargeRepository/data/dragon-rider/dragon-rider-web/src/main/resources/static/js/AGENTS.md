# static/js

Scripts for the Thymeleaf console.

## Own files
- `dragon-rider.js`: view helpers. Shows alert messages and toggles features via AJAX GET to the current URL with `op=enable|disable&uid=<id>`. Function names contain hyphens (e.g. `dragon-rider_disable`), which are not valid JavaScript identifiers, so the file cannot parse as written.
- `dragon-rider-client.js`: small demo of a `DragonRiderClient(apiUrl, apiKey)` prototype with an inheritance example; instantiates a client for `http://localhost:8082` and logs (French comments, leftover tutorial code).
- `base.js`: adds a CSS class to every third `.subnavbar li`.

## Vendored (do not edit)
- `bootstrap.js`, `bootstrap-datetimepicker.min.js`, `jquery.dataTables.min.js`.

## Subfolders
- `jquery`: jQuery 1.7.2 and 1.9.1 (the header loads 1.9.1).
- `jqplot`: jqPlot charting library.
