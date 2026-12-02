# Outlook Google Calendar Sync (OGCS) basics

OGCS is a free, open-source Windows app. It copies events between Outlook and Google Calendar. It can run one way or both ways. It runs on your PC, so the PC must be on for a sync to run. OGCS does not run on a Mac.

Last checked: 29 November 2026

## Which version?

| Your Outlook | OGCS version |
| --- | --- |
| Classic Outlook on the PC | v2 or v3 |
| New Outlook for Windows | v3 only |
| Outlook Online (Microsoft 365 cloud account) | v3 only |

Microsoft says COM add-ins, which v2 uses, are not supported in new Outlook for Windows. Version 3 is still labeled alpha. Test it on a spare calendar first.

## Set it up

1. Download the installer from the project site. Or download the portable ZIP and unzip it.
2. Install and start OGCS.
3. On the **Settings** tab, pick the Outlook mailbox and calendar. In v2, classic Outlook must be installed. In v3, you can use Outlook Online.
4. On the Google sub-tab, click **Retrieve calendars** and sign in. Choose the Google calendar.
5. On the **Sync** tab, choose the direction and how often to run. The project says scheduled syncs run at most every 15 minutes. Save.
6. Click **Start Sync**. Make a test event on one side and check the other. Change its time. Delete it. Confirm each result before you trust it.

## Limits to know

- Deletions can reach both calendars. The project says OGCS must keep running in the background for deletions to sync safely.
- Download only from the project site or its GitHub page. The project's known-issues page says antivirus software may flag OGCS by mistake, and Windows SmartScreen may block the download.

## Checks

- **COM errors** (for example 0x80040154). The project says these normally point to your Office install. Reboot, then run Office Repair. Or try v3, which needs no Outlook client.
- **Quota exceeded or error 503.** All OGCS users share one Google quota. It can run out.
- **Duplicates.** Check whether **Disable deletions** is ticked. Do not move events across the sync date window.
- **"Need admin approval" on a work account.** Only your administrator can change it. Ask IT.
- **Wrong times.** Update to the current release.

## No-install option

Outlook can subscribe to a Google calendar from the web. That view is read-only and one-way. Microsoft says an imported calendar is a snapshot. We found no fixed refresh time on Microsoft's or Google's pages.

## Sources

- [OGCS project site: Quick Start Guide](https://www.outlookgooglecalendarsync.com/guide/quickstart)
- [OGCS project site: Application Versions](https://www.outlookgooglecalendarsync.com/guide/install)
- [OGCS wiki: FAQs](https://github.com/phw198/OutlookGoogleCalendarSync/wiki/FAQs)
- [OGCS wiki: Limitations](https://github.com/phw198/OutlookGoogleCalendarSync/wiki/Limitations)
- [OGCS wiki: Known issues](https://github.com/phw198/OutlookGoogleCalendarSync/wiki/Known-Issues)
- [Microsoft Learn: Develop Outlook add-ins for the new Outlook on Windows](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/one-outlook)
- [Microsoft Support: View your Google Calendar in Outlook](https://support.microsoft.com/en-us/outlook/calendar/see-your-google-calendar-in-outlook)

Longer version, with more checks: https://syncdate.app/blog/outlook-google-calendar-sync-ogcs-guide
