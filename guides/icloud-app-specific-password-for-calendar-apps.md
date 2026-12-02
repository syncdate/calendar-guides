# Create an iCloud app-specific password for a calendar app

An app-specific password lets an app from another company sign in to your Apple Account. You do not give the app your main password. Calendar apps often ask for one when they connect to iCloud over CalDAV.

Last checked: 30 November 2026

## Before you start

Your Apple Account needs two-factor authentication. Apple says you must have it to create and use app-specific passwords. Most accounts already have it.

## Create the password

1. Go to account.apple.com and sign in.
2. Open **Sign-In and Security**.
3. Select **App-Specific Passwords**.
4. Select **Generate an app-specific password**.
5. Follow the steps on the screen. If Apple asks for a label, use the app name.
6. Copy the generated password into the app. Copy the password, not the label.

## Enter it in the calendar app

- **User name:** your Apple Account email address.
- **Password:** the app-specific password, not your Apple Account password.
- **Server:** many apps fill this in. If yours asks, read its help.

Some apps now offer Apple's **Allow** sign-in instead. You enter your Apple Account email, then click **Allow** when Apple asks. If an app does not support it, use an app-specific password.

## Checks: the app says "Unauthorized" or "wrong password"

1. You pasted the label, not the generated password.
2. The user name is not your full Apple Account email address.
3. You changed or reset your Apple Account password. Apple revokes all app-specific passwords when you do. Make a new one for each app.
4. The password was revoked. Open **App-Specific Passwords** and see if it is still listed.
5. A space came along with the paste. Clear the field and paste again.

## Limits

Apple states no expiry date. You can have up to 25 active app-specific passwords. Make one for each app. Then you can revoke one app without breaking the others.

## Revoke a password

1. Sign in at account.apple.com.
2. Open **Sign-In and Security**, then **App-Specific Passwords**.
3. Select **Remove** next to one password, or select **Revoke All**.

The app that used the password is signed out until you make a new one. To remove an **Allow** authorization, open **Sign-In and Security**, select **Account Data Sharing**, then choose **Remove access**.

## Sources

- [Apple Support: Sign in to apps with your Apple Account using app-specific passwords](https://support.apple.com/en-us/102654)
- [Apple Support: Two-factor authentication for Apple Account](https://support.apple.com/en-us/102660)
- [Apple Support: Access your iCloud Mail, Calendar, and Contacts in third-party apps](https://support.apple.com/121539)

Longer version, with more checks: https://syncdate.app/blog/icloud-app-specific-password-calendar
