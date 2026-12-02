# Subscribe to an ICS link in Google Calendar

You can add an ICS link to Google Calendar so its events show in a separate calendar. Google does not say how often it checks the link. Changes can arrive late.

Last checked: 1 December 2026

## Steps

1. Open Google Calendar in a browser on a computer. Google says you must use a computer to subscribe. The phone app cannot do it.
2. On the left, next to **Other calendars**, click **Add other calendars** (the plus sign).
3. Choose **From URL**.
4. Paste the link. Use the full link to the `.ics` data, not the address of a web page.
5. Click **Add calendar**.

The calendar appears under **Other calendars**. Menu names can change, so compare them with your screen.

## Subscribe or import?

- **Subscribe** gives Google a link. Google reads it and shows the events in their own calendar.
- **Import** gives Google a file. Google copies the events once. Google says imported events do not stay in sync, and guests and conference data are not imported.

Subscribe when the source keeps changing. Import when you want a one-time copy.

## How long do updates take?

Google publishes no refresh time for a calendar added by URL. The help pages list no refresh button. We give no number, because Google gives none.

## Checks: the calendar is empty

1. **The link opens a web page.** The link must serve the calendar data itself.
2. **The link starts with `webcal://`.** Change `webcal://` to `https://` and add it again.
3. **The source made a new link.** Copy a fresh link from the source.
4. **The feed needs a sign-in.** Google says you can only add a calendar by link if that calendar is public. If the link asks for a sign-in, Google cannot read it.

   Google's rule is about adding another person's calendar by link. A Google calendar's "Secret address in iCal format" is a different link. Google says it gives another application read-only access to your calendar, that only you should know it, and that **Reset** makes a new address if it leaks ([Google Calendar Help: Sync your calendar with another computer application](https://support.google.com/calendar/answer/37648)). Google's pages do not say whether the From URL box accepts a secret address. Test it with one calendar.
5. **Wrong week.** Move to a week that has events.

## On a phone

Google says you cannot subscribe in the Calendar app for Android, iPhone or iPad. Add the link on the web first. Then, in the app, check that the box next to the calendar name is ticked and that Sync is on.

## Remove or hide the calendar

To hide it, untick it under **Other calendars**.

To remove it:

1. Click the gear icon, then **Settings**.
2. In the left column, select the calendar.
3. Click **Remove calendar**, then **Unsubscribe**.
4. Click **Remove calendar** again to confirm.

## Sources

- [Google Calendar Help: Subscribe to someone else’s calendar](https://support.google.com/calendar/answer/37100)
- [Google Calendar Help: Import events to Google Calendar](https://support.google.com/calendar/answer/37118)
- [Google Calendar Help: Delete or unsubscribe from a calendar](https://support.google.com/calendar/answer/37188)
- [Google Calendar Help: Fix sync problems with the Google Calendar app](https://support.google.com/calendar/answer/6261951)

Longer version, with more checks: https://syncdate.app/blog/subscribe-ics-google-calendar
