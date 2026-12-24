---
description: >-
  Protect your Spike account with a 6-digit code from an authenticator app. Set it up, sign in with a code, use backup codes and turn off 2FA for members.
---

# Two-factor authentication

<figure><img src="../.gitbook/assets/administration/two-factor-account-card-on.png" alt="Two-factor authentication card on the Account page in Spike, showing On since Nov 2, 2026, 10 unused backup codes and the New backup codes and Turn off buttons"><figcaption><p>Two-factor authentication is on for this account.</p></figcaption></figure>

## Overview

Two-factor authentication (2FA) adds a second step to sign-in. After your password, Spike asks for a 6-digit code from an authenticator app on your phone, like Google Authenticator, 1Password or Authy. Someone who knows your password still cannot sign in without the code.

You turn 2FA on for your own account. Admins can see who has it on and turn it off for a member who is locked out. This page covers:

* [Turn on 2FA](#turn-on-2fa)
* [Sign in with a code](#sign-in-with-a-code)
* [On the Spike mobile app](#on-the-spike-mobile-app)
* [Backup codes](#backup-codes)
* [Turn off 2FA](#turn-off-2fa)
* [Require 2FA for your organization](#require-2fa-for-your-organization)
* [Turn off a member's 2FA (admins)](#turn-off-a-members-2fa-admins)
* [Lost your phone?](#lost-your-phone)
* [Security emails](#security-emails)
* [Troubleshooting](#troubleshooting)
* [FAQs](#faqs)

---

## Turn on 2FA

You need an authenticator app on your phone.

1. Open your [Account](https://app.spike.sh/account) page and find the **Two-factor authentication** card.
2. Click **Turn on**.

<figure><img src="../.gitbook/assets/administration/two-factor-account-card-off.png" alt="Two-factor authentication card on the Account page, with the text Protect your account with a 6-digit code from an authenticator app and the Turn on button"><figcaption><p>Click Turn on in the Two-factor authentication card.</p></figcaption></figure>

3. The **Turn on two-factor authentication** dialog opens. Scan the QR code with your authenticator app.
4. If you cannot scan the QR code, click the copy icon next to **Copy code**. Spike copies the key. Paste the key in your authenticator app. The dialog does not show the key. The app shows the account as "Spike:" and your email.
5. Enter the code from the app in **6-digit code from authenticator app**.
6. Click **Turn on**. You can also push Enter. The button is available when the field has 6 digits.

<figure><img src="../.gitbook/assets/administration/two-factor-set-up-dialog.png" alt="Turn on two-factor authentication dialog with a QR code, the key to enter by hand, the 6-digit code from the app field and the Verify button"><figcaption><p>Scan the QR code, then enter the code from the app.</p></figcaption></figure>

If the code is not correct, Spike shows an error. Spike clears the 6-digit field and puts the cursor in it again. Enter the code that the app shows now.

7. Spike shows **Save your backup codes**. Copy the codes with the copy icon (**Copy codes**), or save them as a file with the download icon (**Download**). The file is `spike-backup-codes.txt`.
8. Tick **I have saved these codes** and click **Done**.

<figure><img src="../.gitbook/assets/administration/two-factor-backup-codes.png" alt="Save your backup codes dialog with ten backup codes, the copy and download icons, the I have saved these codes checkbox and the Done button"><figcaption><p>Save your backup codes, then click Done.</p></figcaption></figure>

2FA is now on. The card shows **On since** with the date, and the number of unused backup codes.

{% hint style="warning" %}
Spike shows the backup codes only once. The dialog closes only through **Done**, so save the codes before you click it. You need them if you lose your phone.
{% endhint %}

Enter the code within 15 minutes of clicking **Turn on**. After that, the setup expires and you must start it again.

You can turn on 2FA only from your own signed-in browser. You cannot set it up from the mobile app.

### When you are new to Spike

People who sign up or join by invite get a 2FA step during setup. Click **Skip for now** to set it up later. The step comes back after 30 days, until you turn 2FA on. People who had an account before 2FA was added do not see this step. They turn it on from the **Account** page.

---

## Sign in with a code

When 2FA is on, every sign-in on the web asks for a code. This includes sign-in with a password, Google, Apple and SAML SSO.

1. Sign in as usual.
2. Spike shows the **Two-factor authentication** step. A box above the step shows your photo, name and email, and a **Log out** button.
3. Open your authenticator app. Enter the current code in **6-digit code from authenticator app**.

Spike checks the code when you enter the 6th digit. There is no button to click for the 6-digit code. If the code is not correct, Spike shows "The code is not correct. Try again." Spike clears the field and puts the cursor in it again.

<figure><img src="../.gitbook/assets/administration/two-factor-sign-in-code-step.png" alt="Two-factor authentication step on the Spike sign-in page, with the 6-digit code field, the Verify button and the Use a backup code instead link"><figcaption><p>Enter the code from your authenticator app.</p></figcaption></figure>

### Use a backup code

Don't have your phone? Use one of your backup codes. See [Backup codes](#backup-codes).

1. Click **Use a backup code instead**.
2. Enter one of your codes in **Backup code**. The field takes 10 characters at most. Dashes and spaces do not count.
3. Click **Verify**. You can also push Enter. **Verify** is available only when the field has 10 characters.

If the backup code is not correct, the code stays in the field and the field turns red. Spike shows "The backup code is not correct, or it was used already." Change the code and try again.

To go back to the 6-digit code, click **Use the authenticator app instead**.

### Log out from the code step

Signed in with the wrong account? Click **Log out** in the box above the step. Spike stops the sign-in and shows the sign-in page again.

### Can't access your account?

At the bottom of the step, click **Contact support**. Your email app opens a new email to support@spike.sh. See [Lost your phone?](#lost-your-phone).

### Time limit

You cannot skip the code step. Enter the code within 5 minutes. After that, Spike closes the step and shows the sign-in page with "Your sign-in expired. Sign in again." Sign in again.

### Remembered browsers

The step has a **Remember this browser for 30 days** checkbox above the code field. When it is ticked, a correct code makes Spike remember the browser for 30 days. Sign-ins from that browser skip the code step in that time. When you clear the checkbox, Spike does not remember the browser.

Spike keeps your last choice. The next time, the checkbox shows that choice. The checkbox is ticked if you never changed it.

Spike forgets every remembered browser when:

* You turn 2FA off and on again.
* You are signed out everywhere. For example, after you click **This wasn't me** in a [security email](#security-emails), or when an admin turns off your 2FA.

### Wrong codes

After 5 wrong codes, Spike blocks new codes for 15 minutes. Spike shows "Too many wrong codes. To protect your account, Spike blocked new codes for N minutes." Each new wait is twice as long as the last one, up to 24 hours. Wrong app codes and wrong backup codes count apart. Spike never locks your account.

### Status page dashboard

If you sign in to the [status page dashboard](https://statuspage.spike.sh), you get the same code step.

---

## On the Spike mobile app

If 2FA is on for your account, or your organization requires it, sign in on the latest version of the Spike app.

1. Sign in with your password, or with Google, Apple or SSO.
2. The app asks for the 6-digit code from your authenticator app. Your password manager can fill in the code.
3. If you don't have your phone, tap **Use a backup code instead** and enter a [backup code](#backup-codes).

An older version of the app cannot ask for the code. It shows "Two-factor authentication is on for this account. Update the Spike app to sign in." Update the app, then sign in again.

{% hint style="info" %}
On Android, sign-in with Google needs the latest version of the app, also when 2FA is off. An older version shows "Update the Spike app to sign in with Google or Apple."
{% endhint %}

A phone that is already signed in keeps working and keeps getting [alerts](../alerts/mobile-app-alerts.md). You do not need to sign in again. If your organization [requires 2FA](#require-2fa-for-your-organization), this changes on the date it is enforced. If your phone session did not give a 2FA code, the app signs you out. Sign in again on the latest version of the app with your code. If you do not have 2FA, set it up on the web first.

Wrong codes on the mobile app and on the web count together. After 5 wrong codes, you must wait a short time before you can try again. See [Wrong codes](#wrong-codes).

### Sign out on the app

When you sign out on the latest version of the app, Spike also ends that phone's session on the server. To sign out a phone that you do not have with you, end its session in **Account → Sessions**. See [Sessions and email change](sessions-and-email-change.md).

---

## Backup codes

Backup codes let you sign in when you don't have your phone. You get 10 codes. Each code works one time.

* A code looks like `k7m3p-x9q2w`.
* Capitals and spaces are fine, and you can leave out the dash.
* You can also use a backup code to [turn off 2FA](#turn-off-2fa) or make new codes.

When you sign in with a backup code and 2 codes or fewer are left, Spike shows "You have N backup codes left. Create new ones in Account." Click **Open Account** to go there. When no codes are left, the message says "You have no backup codes left. Create new ones in Account."

The **Two-factor authentication** card on the **Account** page shows how many unused codes you have. At 2 or fewer, it shows "Only a few backup codes are left. Make new backup codes."

### Make new backup codes

1. Open your [Account](https://app.spike.sh/account) page.
2. In the **Two-factor authentication** card, click **New backup codes**.
3. The **New backup codes** dialog opens. Enter a code from your authenticator app in **6-digit code from authenticator app**.
4. If you don't have your phone, click **Use a backup code instead**. Enter an unused backup code in **Backup code**.
5. Click **Make new codes**. You can also push Enter.
6. Save the new codes with **Copy codes** or **Download**.
7. Click **Done**.

If the 6-digit code is not correct, Spike shows an error. Spike clears the field and puts the cursor in it again. A wrong backup code stays in the field.

{% hint style="info" %}
Your old backup codes stop working as soon as you make new ones.
{% endhint %}

---

## Turn off 2FA

1. Open your [Account](https://app.spike.sh/account) page.
2. In the **Two-factor authentication** card, click **Turn off**.
3. The **Turn off two-factor authentication** dialog opens. Enter the current code from your authenticator app in **6-digit code from authenticator app**.
4. If you don't have your phone, click **Use a backup code instead**. Enter an unused backup code in **Backup code**.
5. Click the red **Turn off** button. You can also push Enter.

If the 6-digit code is not correct, Spike shows an error. Spike clears the field and puts the cursor in it again. Enter the code that the app shows now.

{% hint style="warning" %}
Turning off 2FA signs you out of all your other sessions, the mobile app and MCP connections. The browser you use stays signed in.
{% endhint %}

---

## Require 2FA for your organization

Admins can make 2FA necessary for all members of the organization. Only organizations on the Enterprise plan see this setting. Any admin can turn it on.

### Turn on the requirement

1. Open [Settings > Security](https://app.spike.sh/settings/security).
2. Find **Require two-factor authentication**.
3. Turn on the **Require two-factor authentication** switch.
4. In **It will be enforced on**, select the date. The default date is 7 days from today. You can select a date up to 30 days from today.
5. Click **Save**.

When you turn on the requirement, Spike sends an email to every member. A change of the date later sends no email.

### Before the date

Members who do not have 2FA can still use Spike. Spike reminds them to set it up:

* On the web, the dashboard shows a banner: "Your organization requires two-factor authentication from" and the date. Click **Set it up** to open the **Two-factor authentication** card.
* After they sign in on the web, Spike shows the 2FA step. They can click **Skip for now** until the date. The step comes back at the next sign-in.
* On the Spike mobile app, the **Account** tab shows a reminder with the date. Tap **Open Spike on the web** to set up 2FA there.

### On and after the date

* On the web, a member without 2FA must set it up before they can use Spike. The 2FA step has no **Skip for now**.
* On the phone, the app signs out members whose phone session did not give a 2FA code. They must sign in again on the latest version of the app with their code.
* A member without 2FA must set it up on the web first. Until then, sign-in on the app shows "Your organization requires two-factor authentication. Set it up on the web, then sign in here."

### While the requirement is on

Members cannot turn off 2FA. The **Two-factor authentication** card shows "Your organization requires two-factor authentication." Members can still use **New backup codes**. See [Make new backup codes](#make-new-backup-codes).

### Turn off the requirement

1. Open [Settings > Security](https://app.spike.sh/settings/security).
2. Turn off the **Require two-factor authentication** switch.
3. Click **Save**.

Members keep 2FA turned on.

If your organization leaves the Enterprise plan, Spike turns off the requirement. Spike sends an email to the admins. Members keep 2FA turned on.

### Members who cannot sign in

A member who lost their phone and has no backup codes cannot sign in. The member must ask an admin to [turn off their 2FA](#turn-off-a-members-2fa-admins).

---

## Turn off a member's 2FA (admins)

When a member loses their phone and their backup codes, an organisation admin can turn off their 2FA. Organisation admins are members with the Admin or Manager role, or a custom role with admin access. See [Roles and access](roles-and-access.md).

Open [Settings > Access control](https://app.spike.sh/settings/access-control). As an admin, you see the 2FA status of each member:

* **2FA**: 2FA is on. Hover over it to see the date, like "2FA on since Nov 2, 2026".
* **No 2FA**: 2FA is off.

Click **2FA not set up** to show only members who have 2FA off.

<figure><img src="../.gitbook/assets/administration/two-factor-access-control-members.png" alt="Member list on the Access control page, with 2FA and No 2FA badges under each member and the 2FA not set up filter"><figcaption><p>Each member shows 2FA or No 2FA on the Access control page.</p></figcaption></figure>

### Turn off 2FA for one member

1. Click the **⋮** menu on the member's row and select **Turn off 2FA**.
2. Spike asks "Turn off 2FA for" and the member's name. Type `delete` in **Type delete to confirm**.
3. Click **Turn off 2FA**.

<figure><img src="../.gitbook/assets/administration/two-factor-reset-dialog.png" alt="Reset 2FA for Ana Oliveira dialog, with delete typed in the Type delete to confirm field and the Reset 2FA button"><figcaption><p>Type delete to confirm.</p></figcaption></figure>

Spike confirms with "2FA turned off for" and the member's name.

### Turn off 2FA for many members

1. Tick the box next to each member. To select all members with 2FA on, tick the box in the header row.
2. Click **Turn off 2FA (N)**, where N is the number of members you selected.
3. Type `delete` in **Type delete to confirm** and click **Turn off 2FA**.

Spike confirms with "2FA turned off for N members". You can turn off 2FA for up to 100 members at a time.

### What it does

* It deletes the member's authenticator setup and backup codes.
* The member signs in without a code until they set up 2FA again in **Account**.
* The member is signed out everywhere: the web, the mobile app, MCP connections and remembered browsers.
* The member gets an email about it.

{% hint style="info" %}
You cannot turn off your own 2FA from **Access control**. Use **Turn off** on your **Account** page.
{% endhint %}

---

## Lost your phone?

Try these steps in order:

1. **Sign in with a backup code.** On the code step, click **Use a backup code instead**. Once you are signed in, you can [make new backup codes](#make-new-backup-codes) or [turn off 2FA](#turn-off-2fa) with another backup code. Then set up 2FA again on your new phone.
2. **Ask an admin of your organisation.** They can [turn off your 2FA](#turn-off-a-members-2fa-admins). Then sign in with your password only and set up 2FA again.
3. **Write to Spike support.** If you have no backup codes and no other admin can help, write to [support@spike.sh](mailto:support@spike.sh). Spike support first confirms that you are the owner of the account. Then the reset happens at once:
   * 2FA is turned off for your account.
   * You are signed out everywhere: the web, the mobile app, MCP connections and remembered browsers.
   * You and the other admins of your organisation get an email about the reset.

To sign out the lost phone, end its session in **Account → Sessions**. See [Sessions and email change](sessions-and-email-change.md).

---

## Security emails

Spike sends you an email for each 2FA change on your account, for a change of your organization's 2FA rule, and when someone asks to change your email. The emails show the time in UTC. You cannot turn them off.

| Email subject | When Spike sends it |
| --- | --- |
| "[Security] - Two-factor authentication is on for your Spike account" | You turned 2FA on. |
| "[Security] - Two-factor authentication is off for your Spike account" | You turned 2FA off. |
| "[Security] - New backup codes for your Spike account" | You made new backup codes. |
| "[Security] - Spike blocked sign-in attempts on your account" | Too many wrong codes were entered at sign-in, on the web or on the app, and a wait started. |
| "[Security] - An admin turned off 2FA on your account" | An admin of your organisation turned off your 2FA. |
| "[Security] - Spike support turned off 2FA on your account" | Spike support turned off your 2FA. |
| "[Security] - Spike support turned off 2FA for a member of your organisation" | Spike support turned off 2FA for a member, and you are an admin of the organisation. |
| "[Security] - Your organization now requires two-factor authentication on Spike" | You turned on the requirement for your organization. |
| "[Security] - Your organization requires two-factor authentication on Spike" | Another admin turned on the requirement for your organization. |
| "[Security] - Your organization no longer requires two-factor authentication on Spike" | Your organization left the Enterprise plan, and you are an admin. |
| "[Security] - A new email was requested for your Spike account" | Someone asked to change the email of your account. Spike sends it to your current email. See [Change your email](sessions-and-email-change.md#change-your-email). |

### This wasn't me

The emails about 2FA on, 2FA off, new backup codes, blocked sign-in attempts and a new email have a **This wasn't me** link. Click it if you did not make the change. The link opens **Secure your account**. Click **Log me out everywhere** to sign out of Spike on all devices, including the mobile app. Then set a new password. For a new email, this also cancels the change.

The link works one time and expires after 30 minutes. Your 2FA stays as it is.

---

## Troubleshooting

| You see | What it means | Fix |
| --- | --- | --- |
| "The code is not correct. Try again." | The code from the app is wrong, or it already changed. | Enter the code that the app shows now. Check that the time on your phone is set automatically. |
| "The backup code is not correct, or it was used already." | The backup code is wrong, or you used it before. | Enter another unused backup code. |
| "Too many wrong codes. To protect your account, Spike blocked new codes for N minutes." | 5 wrong codes were entered at sign-in, on the web or on the app. | Wait for the time shown, then try again. |
| "Too many wrong codes. Try again in N minutes." | 5 wrong codes were entered on the **Account** page. | Wait for the time shown, then try again. |
| "Two-factor authentication is on for this account. Update the Spike app to sign in." | Your Spike mobile app is an older version. It cannot ask for the code. | Update the app. See [On the Spike mobile app](#on-the-spike-mobile-app). |
| "Update the Spike app to sign in with Google or Apple." | Your Spike app on Android is an older version. It cannot sign in with Google. | Update the app. |
| "Your organization requires two-factor authentication. Set it up on the web, then sign in here." | Your organization requires 2FA, and you have not set it up. | [Turn on 2FA](#turn-on-2fa) on the web, then sign in on the app. |
| "Your sign-in expired. Sign in again." | More than 5 minutes passed on the code step. | Sign in again and enter the code. |
| "The two-factor setup expired. Start it again." | More than 15 minutes passed after you clicked **Turn on**. | Close the dialog and click **Turn on** again. |
| "The code is not correct. Enter the current code from your authenticator app." | The code you entered during setup, to make new backup codes, or to turn off 2FA, is wrong. | Enter the code that the app shows now. |
| "You cannot reset your own 2FA here. Use "Turn off" in Account." | You tried to turn off your own 2FA from **Access control**. | Use **Turn off** on your **Account** page. |
| "Could not turn off 2FA." | The change did not go through. | Try again. If it fails again, write to support. |
| No **Turn off 2FA** item in the member menu | The member has 2FA off, the row is your own, or you are not an organisation admin. | Ask an organisation admin. |

---

## FAQs

### Can an admin make 2FA required for everyone?

Yes, if your organization is on the Enterprise plan. See [Require 2FA for your organization](#require-2fa-for-your-organization). Admins can see who has 2FA on with the **2FA not set up** filter on [Access control](https://app.spike.sh/settings/access-control).

### Does the mobile app ask for a code?

Yes, in the latest version of the app. See [On the Spike mobile app](#on-the-spike-mobile-app).

### Does 2FA change how API keys work?

No. 2FA applies to signing in on the web.

### Which authenticator app can I use?

Any app that makes 6-digit time-based codes, like Google Authenticator, Microsoft Authenticator, 1Password or Authy.

### I use Google, Apple or SSO to sign in. Do I still need a code?

Yes. After you sign in with Google, Apple or SAML SSO on the web, Spike asks for the code. See [Single Sign-On (SSO)](sso.md) and [Sign-in rules](sign-in-rules.md).

### Can I use 2FA on more than one phone?

Scan the QR code, or paste the copied key, on each phone during setup. After setup, Spike does not show the QR code again. To add a phone later, turn 2FA off and on again.

### Still stuck?

Write to [support@spike.sh](mailto:support@spike.sh).
