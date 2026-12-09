---
description: "Step-by-step guide to connect Oh Dear to Spike with Oh Dear's built-in Spike channel and receive Phone, SMS, and Slack alerts for uptime and monitor health issues."
---

# Integrate Spike with Oh Dear

Spike is built into [Oh Dear](https://ohdear.app) as a notification channel. Copy one URL from Spike, pick **Spike** in Oh Dear, and every alert you choose becomes a Spike incident.

### Service and integration

In Spike, open the service that should receive Oh Dear alerts, or create a new one. Add an integration, pick **Oh Dear**, and choose the escalation policy to alert. Then click **Copy Webhook**. The URL looks like `https://hooks.spike.sh/<token>/push-events`.

{% content-ref url="create-integration-and-service-on-dashboard.md" %}
[create-integration-and-service-on-dashboard.md](create-integration-and-service-on-dashboard.md)
{% endcontent-ref %}

{% hint style="warning" %}
Keep this URL private. Anyone who has it can create incidents on your service.
{% endhint %}

### Add Spike in Oh Dear

### Step 1

In Oh Dear, go to your team notifications page ([https://ohdear.app/team-settings/notifications](https://ohdear.app/team-settings/notifications)) and click **Add configuration**.

### Step 2

Pick **Spike** from the list, and paste the URL.

### Step 3

Choose the events that should reach Spike. They apply to all your monitors. To get incidents for one monitor only, add the configuration on that monitor's notification settings page instead.

### Step 4

Open the dropdown next to the configuration and choose **Send test notification**. Then choose **Show webhook log** in the same dropdown to see Spike's response. A `200` means Spike accepted the call. A `404` means Spike doesn't know the URL, for example because the integration was deleted. Copy a fresh URL from Spike and update the configuration.

{% hint style="success" %}
This integration auto resolves incidents for all 15 Oh Dear check types that send a recovery: HTTP, ping, and TCP uptime, certificates, broken links, mixed content, DNS, DNS blocklists, domain expiry, ports, sitemaps, Lighthouse, performance, application health, and AI checks.
{% endhint %}

Some events never have a recovery, like certificate changed or DNS record changed. They create an incident that stays open until you resolve it. If you don't want those to alert anyone, leave them unchecked in Oh Dear.

Also, we do not create incidents when a new monitor is added to your Oh Dear account.

{% hint style="info" %}
Already sending Oh Dear alerts to Spike through a generic webhook? Add a **Spike** configuration with the same URL, then remove the old webhook so alerts don't arrive twice.
{% endhint %}
