# Show an Outlook calendar in Google Calendar

To see Outlook events in Google Calendar, publish the Outlook calendar and add its ICS link in Google. Google then shows the events in a separate, read-only calendar. Google does not say how often it checks the link.

Last checked: 1 December 2026

## Steps

1. Use Outlook on the web, new Outlook or Outlook.com. Microsoft's publish steps do not cover classic Outlook.
2. Open **Settings**, then **Calendar**, then **Shared calendars**. In new Outlook, start at the **View** tab and choose **Calendar settings**.
3. Under **Publish a calendar**, pick the calendar and the level of detail. Click **Publish**.
4. Copy the **ICS** link. Do not copy the HTML link. The HTML link is for browsers.
5. Test it. Paste the ICS link into a private browser window. It should download an ICS file with no sign-in request.
6. On a computer, open Google Calendar. Next to **Other calendars**, click **Add other calendars**, choose **From URL**, paste the link and click **Add calendar**.

## What you get

- The calendar is read-only. Microsoft says HTML and ICS calendars are read-only.
- Events flow one way, from Outlook to Google.
- The calendar sits apart from your main Google calendar. A booking or free/busy tool may not count it. Check the tool you use.
- Google publishes no refresh time for calendars added by URL, so plan for a delay.

## Keep the link private

Anyone with the link can see the calendar. If the link spreads too far, disable publishing, publish again, and add the new link in Google. Remove the old calendar in Google.

## Checks

- **A share invitation does not reach Gmail.** Microsoft says a Gmail user can accept an invitation only with a Microsoft 365 or Outlook.com account. Use the publish route instead.
- **"Publish a calendar" is missing.** Microsoft says sharing may not be available, or may be limited to your organization. Check that you use new Outlook or Outlook on the web. Then ask your administrator. On a work account, the sharing policy needs an Anonymous entry that permits calendar sharing.
- **Google shows nothing.** Check that the link downloads without a sign-in. Google says a calendar added by link must be public.
- **Phone.** Google says you cannot subscribe in the Calendar app for Android, iPhone or iPad. Add the link on a computer.

## Sources

- [Microsoft Support: Share an Outlook calendar as view-only with others](https://support.microsoft.com/outlook/sharing/share-an-outlook-calendar-as-view-only-with-others)
- [Microsoft Support: Introduction to publishing Internet Calendars](https://support.microsoft.com/en-us/outlook/introduction-to-publishing-internet-calendars)
- [Microsoft Learn: Publish and subscribe to calendars in Exchange Online](https://learn.microsoft.com/en-us/exchange/sharing/publish-subscribe-calendars)
- [Microsoft Learn: Sharing policies in Exchange Online](https://learn.microsoft.com/en-us/exchange/sharing/sharing-policies/sharing-policies)
- [Google Calendar Help: Subscribe to someone else’s calendar](https://support.google.com/calendar/answer/37100)

Longer version, with more checks: https://syncdate.app/blog/outlook-calendar-in-google-calendar
