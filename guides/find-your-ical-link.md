# Find your iCal (ICS) link in Google, Outlook and iCloud

An iCal link, also called an ICS link, points to the calendar data itself. It usually ends in `.ics` or starts with `webcal://`. It is not the address you see in the browser when you open your calendar. That address shows a web page.

Last checked: 28 November 2026

## Google Calendar

1. Open Google Calendar on a computer.
2. Next to the calendar you want, click the three-dot menu.
3. Choose **Settings and sharing**.
4. Scroll to **Integrate calendar**.
5. Copy the **Secret address in iCal format**. It ends in `/basic.ics`.

Keep this address private. Google says not to share it. If it leaks, use **Reset** on the same page to get a new one.

## Outlook (Outlook on the web or Outlook.com)

1. Open Outlook Calendar on the web.
2. Click the gear icon, then go to **Calendar**, then **Shared calendars**.
3. Under **Publish a calendar**, pick the calendar.
4. Pick the lowest level of detail that still works for you.
5. Click **Publish**.
6. Copy the **ICS** link. Do not copy the HTML link.

Anyone who has this link can see the calendar. Treat it like a password.

## iCloud

1. Go to icloud.com/calendar and sign in.
2. Click the share icon next to the calendar.
3. Turn on **Public Calendar**.
4. Click **Copy Link**. The link starts with `webcal://`.

On an iPhone, open Calendar and tap **Calendars**. Tap the info button next to the iCloud calendar, turn on **Public Calendar**, then use **Share Link**. Anyone with the link can read the calendar.

## Why it fails

- **You copied the browser address.** Google's embed address (`calendar.google.com/calendar/embed?src=...`) shows a web page. Use the secret address in iCal format.
- **The publish option is missing in Outlook.** Check that you use Outlook on the web or Outlook.com. On a work account, an administrator can turn publishing off. Ask your administrator.
- **The secret address is missing in Google.** On a work or school calendar, ask your administrator.
- **The link stopped working.** Google's Reset and Outlook's publish-again step both make a new link. The old one is then dead.

## Sources

- [Google Calendar Help: Sync your calendar with another computer application](https://support.google.com/calendar/answer/37648)
- [Microsoft Support: Share an Outlook calendar as view-only with others](https://support.microsoft.com/outlook/sharing/share-an-outlook-calendar-as-view-only-with-others)
- [Microsoft Support: Introduction to publishing Internet Calendars](https://support.microsoft.com/en-us/outlook/introduction-to-publishing-internet-calendars)
- [Apple Support: Share a calendar on iCloud.com](https://support.apple.com/guide/icloud/share-a-calendar-mm6b1a9479/icloud)
- [Apple Support: Share iCloud calendars on iPhone](https://support.apple.com/guide/iphone/share-icloud-calendars-iph7613c4fb/ios)

Longer version, with more checks: https://syncdate.app/help/ical-urls
