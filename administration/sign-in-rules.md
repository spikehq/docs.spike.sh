---
description: "Control which sign-in methods your team can use, and restrict Spike access by email domain, as an organisation admin."
---

# Sign-in rules

As an admin, you can enforce authentication via **Google** or **SAML SSO** for all members. SAML SSO requires pre-configuration before it can be enforced.

To configure, visit [Settings > Organisation](https://app.spike.sh/settings/general/organisation).

Each member can also protect their own account with a code from an authenticator app. See [Two-factor authentication](two-factor-authentication.md).

<figure><img src="../.gitbook/assets/administration/administration-sign-in-rules-1.png" alt="Sign-in rules on Spike"><figcaption></figcaption></figure>

## Enforce Google or SAML SSO

When enabled:

- **Google Sign-In:** Members must connect their Google accounts to log in.
- **SAML SSO:** Members must authenticate through your identity provider.

{% hint style="info" %}
The invite sign-up page automatically shows only the allowed sign-in method.
{% endhint %}

## Restrict email domains

Restrict sign-ins to specific email domains. Once configured, only members with an approved domain can join and log in to Spike.
