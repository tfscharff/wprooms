# wprooms — Reserve a Room

No-code WordPress plugin for study-room booking. Staff manage rooms and rules under
**Reserve a Room** in wp-admin; patrons book instantly with the `[reserve_a_room]`
shortcode. Bookable hours come from the [Library Hours](https://github.com/tfscharff/wphours)
plugin. Replaces LibCal Spaces.

- Per-room booking rules, including an optional daily booking limit per patron
- Optionally restrict bookings to one or more email domains
- Choose whether the booking grid shows 12-hour or 24-hour times by default
- Confirmation and cancellation emails, with an optional reply-to address
- Stores bookings in a dedicated database table
- Hide a room temporarily (renovation, cleaning) for a date range or until you turn it back on
- Statistics dashboard for space and staffing planning, with CSV export
- Keeps no patron data once a reservation is over

## Statistics and privacy

**Reserve a Room → Statistics** shows how the rooms are used over any date range:

- A weekday × hour heatmap of how much open room-time was booked, marking hours when
  every room was booked at once
- Most used rooms, busiest times of day and days of the week
- How far ahead people book (median, average, and a breakdown), and how long they book for
- Cancellations: rate, how much notice was given, and whether the patron or staff cancelled
- Requests turned away because the time was taken, the daily limit was reached, or the
  email domain wasn't allowed
- Week-by-week hours and reservations

Two CSV downloads cover the same range: a **Summary** of every figure above, and the
anonymous **Records** behind them.

Patron names, emails and cancel links are deleted as soon as a reservation ends (checked
hourly) or is cancelled. Only an anonymous record is kept: room, date and time, length,
when it was booked, and whether it was kept, cancelled or turned away. "In use"
percentages compare booked time with open hours from Library Hours, for the rooms set up
now.

## Install

Download the latest release zip, then in wp-admin: **Plugins → Add New → Upload Plugin**.

### Upgrading from 1.x

2.0.0 renamed the plugin folder from `mcw-reserve-a-room` to `reserve-a-room`, so
WordPress sees it as a new plugin. Rooms, rules and bookings carry over automatically.

1. **Plugins** → deactivate the old **Reserve a Room**, then delete it (this does not
   delete rooms or bookings).
2. Upload `reserve-a-room.zip` and activate it.

## Development

Tests need only PHP, no Composer: `php tests/run.php` (add `-q` for failures and a summary
only). `tests/run.php` stubs WordPress and the database; `tests/cases.php` holds the cases.

The widget and editor JavaScript is tested with Node's built-in runner (no npm install):
`node --test "tests/js/*.test.mjs"`. The tests read the real scripts out of
`reserve-a-room.php` and run them against a small fake DOM.

The `tests/` folder is not part of the release zip.

## Changelog

This project uses [Semantic Versioning](https://semver.org/).

### Unreleased
- New **Reply-to address** setting under Rules. When a patron replies to a confirmation
  email, the reply goes to this address. Leave it empty and the email has no reply-to, so
  replies go to the site's normal From address. The address used to be built into the plugin.
- After updating, the setting starts empty. Until it is filled in, the Reserve a Room page
  shows a notice saying the reply-to address is not set.
- The reply-to address is shown only to staff, not in the public booking settings.

### 2.2.1
- Fix PHP warnings when a settings save contains malformed values (for example a list where
  the time format, a room id, a hide date or an email domain should be text). Such values are
  now ignored quietly. Normal saves from the editor are unchanged.

### 2.2.0
- Hide a room temporarily: tick **Hide this room temporarily** on the room, and optionally
  set **From** and **Until** dates (both inclusive; leave either blank for open-ended). While
  hidden, the room is left out of the booking grid and can't be booked. It comes back by
  itself after the Until date.
- Reservations already made for those days are kept, not cancelled. The Reservations page
  flags them so staff can contact the patron or cancel, and saving the editor says how many
  there are.

### 2.1.1
- Fix lead times for reservations made before 2.1.0: their booking time was saved on the
  WordPress clock rather than library time, so on sites where the two time zones differ they
  looked hours later than they were. Corrected once, automatically, on update.
- "Every room booked" now says "1 hour", not "1 hours".
- The week-by-week list starts at the first week with reservations.

### 2.1.0
- New **Statistics** page: usage heatmap, rooms, busiest times and days, lead time,
  booking length, cancellations, requests turned away and weekly trend, for any date range.
- Download the statistics as CSV (summary or anonymous records).
- Patron data is no longer kept after a reservation ends: an hourly job deletes the name,
  email and cancel link and keeps only an anonymous record. Past reservations already in
  the database are converted the first time it runs.
- Failed booking attempts (time taken, daily limit, email domain) are counted.

### 2.0.0
- **Breaking:** renamed the plugin's folder and file from `mcw-reserve-a-room` to `reserve-a-room`,
  and dropped the "mcw" prefix from everything internal: settings, the bookings
  table, REST API (`/wp-json/reserve-a-room/v1/…`), admin page URLs, and CSS
  classes/ids. See **Upgrading from 1.x** above. Existing rooms, rules and
  bookings move over automatically on activation, and cancel links in
  confirmation emails sent by 1.x keep working.
- Author is now Thomas Scharff.

### 1.2.0
- New **Default time format** setting under Rules: choose whether the
  booking grid opens in 24-hour or 12-hour time. Patrons can still switch
  with the 12h/24h toggle.
- New **Allowed email domains** setting: list one or more domains (one per
  line or comma-separated) and only email addresses at those domains, or
  their subdomains, can book. Leave it empty to let anyone book. Checked on
  the server; the booking form also shows which domains are accepted and
  flags a non-matching address before submitting.

### 1.1.3
- The "i" beside a room name is now a button: click, tap, Enter or Space
  shows the room's note under its name, and Esc or another click hides it.
  The note used to be a hover-only tooltip, which didn't show in Firefox,
  on phones, or from the keyboard.

### 1.1.2
- The grid legend's green and grey swatches take their colors from the
  stylesheet instead of inline styles, and are hidden from screen readers
  (the text beside them already says what they mean). Clears two pa11y
  "inline background colour" warnings; looks the same.

### 1.1.1
- Drop "MCW" from the plugin's display name (now just "Reserve a Room").
  Cosmetic only; internal code identifiers, the option name, and the
  database table are unchanged.

### 1.1.0
- Add a 12-hour/24-hour time format toggle to the front-end booking widget.
  Display-only: switches how times are shown in the grid, aria-labels, and
  reservation form. Submitted data, stored bookings, and confirmation
  emails are unaffected and always use 24-hour time.

### 1.0.8
- Fix: honeypot anti-bot field falsely blocked reservations in Chrome/Edge.
  Chromium autofill matched the hidden field by its `name="website"` and
  silently filled it from saved profile data, tripping the bot check.
  Renamed the field and changed how it's hidden so autofill no longer
  targets it.

### 1.0.7
- Single-source `MCW_ROOMS_VERSION` from the plugin header instead of a
  hardcoded value that could drift.

## License

GPL-2.0+
