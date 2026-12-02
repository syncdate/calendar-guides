# Move an Outlook calendar to Google Calendar once

This guide makes a one-time copy. You save the Outlook calendar as an `.ics` file, then import it into Google Calendar. Later changes in Outlook do not reach Google. 

Last checked: 1 December 2026

## Step 1: Save the file in Outlook

**Classic Outlook for Windows.** Click **File**, then **Save Calendar**. Choose the amount of calendar data and the level of detail. Keep the date range short, because Microsoft warns that a large file can take a while to make.

**New Outlook and Outlook on the web.** We found no Microsoft page with a Save Calendar command for new Outlook. Microsoft says calendar items in `.pst` files are not available there. These versions can publish an ICS link, but Microsoft offers that link for subscribing, not for export. Anyone with the link can see the calendar, so stop publishing when you finish.

## Step 2: Import the file in Google

Use a computer. Google says you can import ICS and CSV files only on a computer.

1. Create a new calendar for the import. Next to **Other calendars**, click **Add other calendars**, then **Create new calendar**. This makes undo easy.
2. Click the gear icon, then **Settings**, then **Import & export**.
3. Click **Select file from your computer** and pick the `.ics` file. If you have a `.zip`, take the `.ics` files out and import each one alone.
4. Choose the new calendar. By default, Google imports into your primary calendar.
5. Click **Import** once.

## What does not move

- Google says guests and conference data are not imported.
- Google says imported events do not stay in sync with the source.
- Google says some apps export repeating events as many single events. Check one after the import.
- Google says to check that the time zone in Google Calendar matches the time zone of the original calendar. Compare a few times.

## Checks

- **The import fails on a big calendar.** Google says it works with files of 1 MB or smaller. Export shorter date ranges and import each file once. Do not overlap the ranges.
- **"Processed zero events."** Google says you can see this if you click Import more than once. Check your calendar before you try again.
- **Duplicates.** Google does not say it removes them. Import each file once, into an empty calendar.

## Undo

We found no undo button for an import. If you imported into a new calendar, delete that calendar. If you imported into your primary calendar, delete the imported events by hand.

## Sources

- [Microsoft Support: Export an Outlook calendar to Google Calendar](https://support.microsoft.com/en-us/outlook/export-an-outlook-calendar-to-google-calendar)
- [Google Calendar Help: Import events to Google Calendar](https://support.google.com/calendar/answer/37118)
- [Google Calendar Help: Fix problems with importing and exporting](https://support.google.com/calendar/answer/45654)
- [Google Calendar Help: Remove or delete a calendar](https://support.google.com/calendar/answer/37188)

Longer version, with more checks: https://syncdate.app/blog/transfer-outlook-calendar-to-google
