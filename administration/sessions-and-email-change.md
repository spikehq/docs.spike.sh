---
description: >-
  See the browsers, phones and apps where you are signed in to Spike, and end a session. Change the email of your account.
---

# Sessions and email change

## Overview

The **Sessions** tab of your **Account** page lists the browsers, phones and apps where you are signed in to Spike. You can end every session other than the browser you use. A change of your email needs your password or a 2FA code, and waits until you confirm the new email. This page covers:

* [See your sessions](#see-your-sessions)
* [End a session](#end-a-session)
* [Change your email](#change-your-email)
* [Troubleshooting](#troubleshooting)

---

## See your sessions

1. Open your [Account](https://app.spike.sh/account) page.
2. Click **Sessions**.

The tab shows "Browsers, phones and apps where you are signed in to Spike." Each row is one session:

* A browser shows the browser and the system, like "Chrome on macOS".
* A phone with the Spike mobile app shows the device, like "iPhone 15" or "Google Pixel 8". A phone that has not told Spike its device yet shows "Phone".
* The Raycast extension shows "Raycast".

The browser you use now is first, with the badge **This browser**. The other sessions follow, the newest first.

---

## End a session

1. Click **End session** on the row.
2. Spike asks **End this session?**
3. Click **End session**. Spike shows "Session ended".

That browser, phone or app is signed out at once. Your other sessions stay signed in.

A phone also stops getting pages when you end its session. If you are on call now, Spike warns: "You are on call now. If this phone gets your pages, you will miss them until you sign in on it again." You can still end the session.

**This browser** has no **End session** button. To end it, sign out.

{% hint style="info" %}
When you sign out on the latest version of the Spike mobile app, Spike also ends that phone's session.
{% endhint %}

---

## Change your email

1. Open your [Account](https://app.spike.sh/account) page.
2. Type the new email in **Email address** and click **Update**.
3. Spike asks **Confirm your email change**. Enter what it asks for:
   * your **Password**, if your account has a password;
   * a 6-digit code from your authenticator app, if [2FA](two-factor-authentication.md) is on. To use a backup code, click **Use a backup code instead**.
4. Click **Confirm**.

If your account has no password and 2FA is off, Spike does not ask for this step.

Spike sends a link to the new email. Your account keeps the current email until you open the link. Under the email field, Spike shows "Waiting for confirmation:" and the new email. The link works for 24 hours.

Spike also sends an email to your current email: "[Security] - A new email was requested for your Spike account". If you did not ask for the change, click **Log me out everywhere** in that email. This cancels the change and signs you out of Spike on all devices. Then set a new password. See [This wasn't me](two-factor-authentication.md#this-wasnt-me).

---

## Troubleshooting

| You see | What it means | Fix |
| --- | --- | --- |
| "The password is not correct." | The password you entered is wrong. | Enter your current password. |
| "Enter a 6-digit code from your authenticator app, or a backup code." | 2FA is on for your account, and no code was entered. | Enter the code that the app shows now, or a backup code. |
| "Email already taken" | Another Spike account uses this email. | Use another email. |
| No **End session** button on a row | The row is the browser you use now. | Sign out to end it. |

---

## FAQs

### Still stuck?

Write to [support@spike.sh](mailto:support@spike.sh).
