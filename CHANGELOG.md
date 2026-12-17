# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.3] - 2026-12-17

### Added

- The `… in files` select has an `in_printer` attribute: `true` when the spool group it counts on is loaded in the AMS. Use it in a dashboard to show which queued colors can print now.

## [0.1.2] - 2026-12-17

### Fixed

- Hold balance alerts for 2 minutes after a booking, so a printed file that is not yet moved and synced is not counted twice.
- Keep tracking a print when ha-bambulab 3.0.1 swaps in the MakerWorld model name as task name. Before, the print counted as missed and nothing was deducted.

## [0.1.1] - 2026-12-14

### Fixed

- Redact the notification chat ID in diagnostics options.

## [0.1.0] - 2026-12-03

### Added

- Repository skeleton, license, CI and release workflow.
- Parser for sliced `.gcode.3mf` files with size limits and safe XML handling.
- Color groups by material, color and note; matching with CIEDE2000.
- Spool ledger with rebase on cloud weight change and duplicate protection.
- Read-only Google Drive client (service account) with separate error causes.
- Print queue coordinator with a stored cache: startup never waits on downloads.
- Read-only Bambu Lab cloud client: login with email code or 2FA, paginated spool list.
- Spool coordinator with a stored list, token expiry warning in Repairs and reauth.
- Config flow: Bambu Lab account, then the Drive folder; reconfigure and options.
- Diagnostics with redaction of tokens, accounts, keys and device serials.
- Sensors per color group (stock, needed, balance) and for queue totals, added and removed with the groups.
- Actions `refresh`, `map_color` and `reset_ledger`; options for nearest color matching.
- Print tracking via ha-bambulab: the file and grams per color are stored at print start; finish books 100 %, failed books the progress reached, each print is booked once. Last deduction sensor.
- Notifications for new spools, negative or low balance, unsliced files and token expiry; via WhatsApp Notifier, any notify entity or a persistent notification. Each event once, combined and rate limited.
- Repair issues for unsliced files and file colors without a spool.
- Stock per color group is a number entity that can be changed in Home Assistant, as a local correction until the cloud weight changes.
- Select per color in the queue to choose the spool it counts against; notification for unknown colors with the nearest spool or the color code to add in Bambu Studio.
- Booking a print prefers the spool that is in the printer.
- Last deduction lists colors that match two loaded spools equally (`ambiguous`). README section on linking spools to the AMS.
- Last deduction names the grams per color group like the stock list (for example `PLA · DHM00001 Zwart`) instead of the raw file color.
- Color group entities have `r`, `g` and `b` attributes (0 to 255) for color pickers that ask for decimal values.
- Renamed to Filament Planner (domain `filament_planner`, repository `ha-filament-planner`).
- Optional done folder: a plate that printed in full is moved there from the queue folder once it is booked. Needs Editor access for the service account; the Drive scope stays read-only without it. Last deduction shows the outcome in `moved`.
- Spools with the same material and color (for example two whites with another note) are told apart by the filament profile id in the sliced file (`tray_info_idx`, such as `GFA01`) and the spool in Bambu Studio. Used for the needed sensors, and at booking only between loaded spools. Each color and profile has its own `… in files` select and fixed choice; a choice from `map_color` still covers the whole color. Cached queue files are parsed again once.
- Attribute `files` on the `… needed` and `… balance` sensors: names of the sliced files that count on that color group. Each entry in `file_colors` lists its files too.
- Own brand icon, README with setup guide, security policy, contributing guide and issue templates.
