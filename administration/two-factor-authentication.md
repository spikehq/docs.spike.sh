---
description: >-
  Protect your Spike account with a 6-digit code from an authenticator app. Set it up, sign in with a code, use backup codes and reset 2FA for members.
---

# Two-factor authentication

<figure><img src="../.gitbook/assets/administration/two-factor-account-card-on.png" alt="Two-factor authentication card on the Account page in Spike, showing On since Nov 2, 2026, 10 unused backup codes and the New backup codes and Turn off buttons"><figcaption><p>Two-factor authentication is on for this account.</p></figcaption></figure>

## Overview

Two-factor authentication (2FA) adds a second step to sign-in on the web. After your password, Spike asks for a 6-digit code from an authenticator app on your phone, like Google Authenticator, 1Password or Authy. Someone who knows your password still cannot sign in on the web without the code.

You turn 2FA on for your own account. Admins can see who has it on and reset it for a member who is locked out. This page covers:

* [Turn on 2FA](#turn-on-2fa)
* [Sign in with a code](#sign-in-with-a-code)
* [Backup codes](#backup-codes)
* [Turn off 2FA](#turn-off-2fa)
* [Reset a member's 2FA (admins)](#reset-a-members-2fa-admins)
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
4. If you cannot scan the QR code, enter the key under **Or enter this key in the app:** in your authenticator app. To copy the key, click the copy icon next to it (**Copy key**). The app shows the account as "Spike:" and your email.
5. Enter the code from the app in **6-digit code from the app**.
6. Click **Verify**. The button is available when the field has 6 digits.

<figure><img src="../.gitbook/assets/administration/two-factor-set-up-dialog.png" alt="Turn on two-factor authentication dialog with a QR code, the key to enter by hand, the 6-digit code from the app field and the Verify button"><figcaption><p>Scan the QR code, then enter the code from the app.</p></figcaption></figure>

If the code is not correct, Spike shows an error. Enter the code that the app shows now.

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
2. Spike shows the **Two-factor authentication** step.
3. Open your authenticator app. Enter the current code in **6-digit code**.
4. Click **Verify**. The button is available when the field has 6 digits.

If the code is not correct, Spike shows "The code is not correct. Try again." Spike clears the field. Enter the code that the app shows now.

<figure><img src="../.gitbook/assets/administration/two-factor-sign-in-code-step.png" alt="Two-factor authentication step on the Spike sign-in page, with the 6-digit code field, the Verify button and the Use a backup code instead link"><figcaption><p>Enter the code from your authenticator app.</p></figcaption></figure>

### Use a backup code

Don't have your phone? Use one of your backup codes. See [Backup codes](#backup-codes).

1. Click **Use a backup code instead**.
2. Enter one of your codes in **Backup code**.
3. Click **Verify**.

If the backup code is not correct, Spike shows "The backup code is not correct, or it was used already." The code stays in the field. Change the code and try again.

To go back to the 6-digit code, click **Use the authenticator app instead**.

### Time limit

You cannot skip the code step. Enter the code within 5 minutes. If you send a code after that, Spike shows the sign-in page with "Your sign-in expired. Sign in again." Sign in again.

### Remembered browsers

When you sign in with a correct code or backup code, Spike remembers the browser for 90 days. Sign-ins from that browser skip the code step in that time.

Spike forgets every remembered browser when:

* You turn 2FA off and on again.
* You are signed out everywhere. For example, after you click **This wasn't me** in a [security email](#security-emails), or when an admin resets your 2FA.

### Wrong codes

After 5 wrong codes, Spike blocks new codes for 15 minutes. Spike shows "Too many wrong codes. Try again in N minutes." Each new wait is twice as long as the last one, up to 24 hours. Wrong app codes and wrong backup codes count apart. Wrong codes in the **Turn off** and **New backup codes** dialogs count too. Spike never locks your account.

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
3. The **New backup codes** dialog opens. Enter a code from your authenticator app in **6-digit code from the app**.
4. If you don't have your phone, click **Use a backup code instead**. Enter an unused backup code in **Backup code**.
5. Click **Make new codes**.
6. Save the new codes with **Copy codes** or **Download**.
7. Click **Done**.

If the code is not correct, Spike shows an error. Enter the code that the app shows now.

{% hint style="info" %}
Your old backup codes stop working as soon as you make new ones.
{% endhint %}

---

## Turn off 2FA

1. Open your [Account](https://app.spike.sh/account) page.
2. In the **Two-factor authentication** card, click **Turn off**.
3. The **Turn off two-factor authentication** dialog opens. Enter the current code from your authenticator app in **6-digit code from the app**.
4. If you don't have your phone, click **Use a backup code instead**. Enter an unused backup code in **Backup code**.
5. Type `delete` in **Type delete to confirm**.
6. Click **Turn off**.

If the code is not correct, Spike shows an error. Enter the code that the app shows now.

{% hint style="warning" %}
Turning off 2FA signs you out of all your other sessions, the mobile app and MCP connections. The browser you use stays signed in.
{% endhint %}

---

## Reset a member's 2FA (admins)

When a member loses their phone and their backup codes, an organisation admin can reset their 2FA. Organisation admins are members with the Admin or Manager role, or a custom role with admin access. See [Roles and access](roles-and-access.md).

Open [Settings > Access control](https://app.spike.sh/settings/access-control). As an admin, you see the 2FA status of each member:

* **2FA**: 2FA is on. Hover over it to see the date, like "2FA on since Nov 2, 2026".
* **No 2FA**: 2FA is off.

Click **2FA not set up** to show only members who have 2FA off.

<figure><img src="../.gitbook/assets/administration/two-factor-access-control-members.png" alt="Member list on the Access control page, with 2FA and No 2FA badges under each member and the 2FA not set up filter"><figcaption><p>Each member shows 2FA or No 2FA on the Access control page.</p></figcaption></figure>

### Reset one member

1. Click the **⋮** menu on the member's row and select **Reset 2FA**.
2. Spike asks "Reset 2FA for" and the member's name. Type `delete` in **Type delete to confirm**.
3. Click **Reset 2FA**.

<figure><img src="../.gitbook/assets/administration/two-factor-reset-dialog.png" alt="Reset 2FA for Ana Oliveira dialog, with delete typed in the Type delete to confirm field and the Reset 2FA button"><figcaption><p>Type delete, then click Reset 2FA.</p></figcaption></figure>

Spike confirms with "2FA reset for" and the member's name.

### Reset many members

1. Tick the box next to each member. To select all members with 2FA on, tick the box in the header row.
2. Click **Reset 2FA (N)**, where N is the number of members you selected.
3. Type `delete` in **Type delete to confirm** and click **Reset 2FA**.

Spike confirms with "2FA reset for N members". You can reset up to 100 members at a time.

### What a reset does

* It deletes the member's authenticator setup and backup codes.
* The member signs in without a code until they set up 2FA again in **Account**.
* The member is signed out everywhere: the web, the mobile app, MCP connections and remembered browsers.
* The member gets an email about the reset.

{% hint style="info" %}
You cannot reset your own 2FA from **Access control**. Use **Turn off** on your **Account** page.
{% endhint %}

---

## Lost your phone?

Try these steps in order:

1. **Sign in with a backup code.** On the code step, click **Use a backup code instead**. Once you are signed in, you can [make new backup codes](#make-new-backup-codes) or [turn off 2FA](#turn-off-2fa) with another backup code. Then set up 2FA again on your new phone.
2. **Ask an admin of your organisation.** They can [reset your 2FA](#reset-a-members-2fa-admins). Then sign in with your password only and set up 2FA again.
3. **Write to Spike support.** If you have no backup codes and no other admin can help, write to [support@spike.sh](mailto:support@spike.sh). Spike support first confirms that you are the owner of the account. Then the reset happens at once:
   * 2FA is turned off for your account.
   * You are signed out everywhere: the web, the mobile app, MCP connections and remembered browsers.
   * You and the other admins of your organisation get an email about the reset.

---

## Security emails

Spike sends you an email for each 2FA change on your account. The emails show the time in UTC. You cannot turn them off.

| Email subject | When Spike sends it |
| --- | --- |
| "[Security] - Two-factor authentication is on for your Spike account" | You turned 2FA on. |
| "[Security] - Two-factor authentication is off for your Spike account" | You turned 2FA off. |
| "[Security] - New backup codes for your Spike account" | You made new backup codes. |
| "[Security] - Too many wrong 2FA codes on your Spike account" | Too many wrong codes were entered at sign-in, and a wait started. |
| "[Security] - Your 2FA was reset by an admin" | An admin of your organisation reset your 2FA. |
| "[Security] - Your 2FA was reset by Spike support" | Spike support reset your 2FA. |
| "[Security] - Spike support reset 2FA for a member of your organisation" | Spike support reset 2FA for a member, and you are an admin of the organisation. |

### This wasn't me

The first four emails have a **This wasn't me** link. Click it if you did not make the change. The link opens **Secure your account**. Click **Sign me out everywhere** to sign out of Spike on all devices, including the mobile app. Then set a new password.

The link works one time and expires after 30 minutes. Your 2FA stays as it is.

---

## Troubleshooting

| You see | What it means | Fix |
| --- | --- | --- |
| "The code is not correct. Try again." | The code from the app is wrong, or it already changed. | Enter the code that the app shows now. Check that the time on your phone is set automatically. |
| "The backup code is not correct, or it was used already." | The backup code is wrong, or you used it before. | Enter another unused backup code. |
| "Too many wrong codes. Try again in N minutes." | 5 wrong codes were entered. | Wait for the time shown, then try again. |
| "Your sign-in expired. Sign in again." | More than 5 minutes passed on the code step. | Sign in again and enter the code. |
| "The two-factor setup expired. Start it again." | More than 15 minutes passed after you clicked **Turn on**. | Close the dialog and click **Turn on** again. |
| "The code is not correct. Enter the current code from your authenticator app." | The code you entered during setup, to make new backup codes, or to turn off 2FA, is wrong. | Enter the code that the app shows now. |
| "You cannot reset your own 2FA here. Use "Turn off" in Account." | You tried to reset your own 2FA from **Access control**. | Use **Turn off** on your **Account** page. |
| "Could not reset 2FA." | The reset did not go through. | Try again. If it fails again, write to support. |
| No **Reset 2FA** item in the member menu | The member has 2FA off, the row is your own, or you are not an organisation admin. | Ask an organisation admin. |

---

## FAQs

### Can an admin make 2FA required for everyone?

No. Each person turns 2FA on for their own account. Admins can see who has it on with the **2FA not set up** filter on [Access control](https://app.spike.sh/settings/access-control).

### Does the mobile app ask for a code?

Not yet. Sign-in on the Spike mobile app does not have a code step. 2FA applies to signing in on the web.

### Does 2FA change how API keys work?

No. 2FA applies to signing in on the web.

### Which authenticator app can I use?

Any app that makes 6-digit time-based codes, like Google Authenticator, Microsoft Authenticator, 1Password or Authy.

### I use Google, Apple or SSO to sign in. Do I still need a code?

Yes. After you sign in with Google, Apple or SAML SSO on the web, Spike asks for the code. See [Single Sign-On (SSO)](sso.md) and [Sign-in rules](sign-in-rules.md).

### Can I use 2FA on more than one phone?

Scan the QR code, or enter the key, on each phone during setup. After setup, Spike does not show the QR code again. To add a phone later, turn 2FA off and on again.

### Still stuck?

Write to [support@spike.sh](mailto:support@spike.sh).
