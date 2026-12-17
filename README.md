
# Daily Check-in Calendar

A mobile-friendly daily calendar for checking off individual days from December 2026 through December 2040.

## Files

- `index.html` — The complete calendar application.
- `README.md` — Instructions for using the calendar.

## How to use

1. Open `index.html` in a modern web browser.
2. Scroll down through the months.
3. December 2026 is the first month.
4. December 2040 is the final month.
5. Tap or click any date to check it.
6. Tap the date again to uncheck it.

Your progress automatically saves in your browser.

## Calendar statistics

The calendar displays three statistics:

### Days checked
The total number of checked dates across the entire calendar.

### Latest streak
The number of consecutive checked days in the latest run of checked dates.

### Longest streak
The longest consecutive sequence of checked dates anywhere in the calendar.

Streaks continue across month and year boundaries.

For example:

- December 1: Checked
- December 2: Checked
- December 3: Checked
- December 4: Unchecked
- December 5: Checked
- December 6: Checked

Latest streak: 2 days

Longest streak: 3 days

## Monthly totals

Every month displays its own checked-day count.

For example:

`15 / 31 checked`

This means 15 days have been checked in that month.

## Reset all

Use the Reset all button to clear every checked date.

The application asks for confirmation before deleting your progress.

## Saving and privacy

The application uses browser localStorage.

Storage key:

`daily_checkin_calendar_2026_2040`

Your information stays in the browser on the device where you use the application.

No account or server is required.

Clearing browser data, using private browsing, or switching devices may result in lost or separate progress.

## Date range customization

The date range is controlled in the JavaScript section of index.html:

```javascript
const START_YEAR = 2026;
const START_MONTH = 11;

const END_YEAR = 2040;
const END_MONTH = 11;
```

Months use zero-based numbering:

- January = 0
- February = 1
- December = 11

## Installation

Keep both files in the same folder:

```text
daily-calendar/
    index.html
    README.md
```

Open `index.html` using a modern browser.

The Read me link at the top of the calendar opens README.md.

## Hosting

You can publish these two files using static website hosting such as GitHub Pages.

Upload both files to the same hosting directory.

Once published, the calendar can be accessed through its website address.
