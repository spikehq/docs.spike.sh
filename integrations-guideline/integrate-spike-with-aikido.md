---
description: >-
  Send Aikido Security findings and Zen runtime attacks to Spike so a new issue alerts your on-call team by phone, SMS, Slack or Teams, and closes itself when Aikido closes the issue.
---

# Integrate Spike with Aikido Security

[Aikido Security](https://www.aikido.dev) scans your code, open-source dependencies, secrets, container images, infrastructure as code and cloud accounts, and raises an **issue** for each finding. Its **Zen** firewall runs inside your applications and reports the attacks it sees.

Aikido sends both to a webhook ([Aikido: Webhooks](https://apidocs.aikido.dev/reference/webhooks)). Point the webhook at a Spike integration URL and every new Aikido issue opens its own incident and pages your on-call rotation. Later events about the same issue land on that incident instead of paging again, and closing the issue in Aikido resolves it.

Nothing is installed anywhere. One webhook covers the whole Aikido workspace.

## What Spike does with each event

Aikido sends one webhook per event, and each names its event in `event_type`:

| Aikido event | What Spike does |
| --- | --- |
| `issue.open.created` | Opens an incident for the issue and pages |
| `issue.closed` | Resolves the issue's open incident |
| `issue.ignored.manual` | Resolves the issue's open incident |
| `issue.unignored` | Opens the issue's incident again |
| `issue.snoozed` | Acknowledges the issue's open incident, which stops its escalation |
| `issue.sla.breached` | Adds to the issue's open incident. Opens the incident again if it was resolved |
| `issue.severity.changed.manual` | Adds to the issue's open incident |
| `zen.attack` | Opens an incident for the attack, blocked or not |
| `zen.attack_wave` | Opens an incident for the wave |
| `zen.outbound.discovered` | Opens an incident for the new outbound connection |
| `ci.gate.failed` | Opens an incident |
| `ci.gate.passed` | Nothing. It does not resolve the `ci.gate.failed` incident |
| `scan.image.finished` | Nothing. It never opens an incident |

An event that closes, ignores, snoozes or re-scores an issue opens nothing when the issue has no open incident in Spike.

{% hint style="warning" %}
**Select every issue event in Aikido, not only new issues.** `issue.closed` is what resolves the incident, and `issue.snoozed` is what acknowledges it. Without them every incident stays open until someone resolves it in Spike.
{% endhint %}

{% hint style="info" %}
Aikido documents the payload of `issue.open.created` and the three Zen events. Spike reads the other issue events by the same `payload.issue_id`. If an issue event arrives without it, Spike does not guess which incident it belongs to: a closing event then resolves nothing.
{% endhint %}

## Incident identity

Spike identifies an issue's incident by `payload.issue_id`, Aikido's id for the issue, and never by the title. Every event about one issue lands on one incident: it opens when Aikido finds the issue, collects later events, and resolves when Aikido closes or ignores it. Two issues are always two incidents, even when they are the same type.

Zen events are identified by what was attacked:

| Zen event | Identity |
| --- | --- |
| `zen.attack` | The service (`payload.service.id`), the attack kind, whether Zen blocked it, and the HTTP method and route |
| `zen.attack_wave` | The service and the source IP address |
| `zen.outbound.discovered` | The service and the host and port it connected to |

Repeated attacks of the same kind on the same route land on one open incident. A blocked attack and one that got through are separate incidents, so a blocked attack's incident never hides one that reached the app.

## Incident title

Aikido sends no title for an issue, so Spike builds one from the issue's type and id:

```
Leaked secret found by Aikido (issue 9876543)
Vulnerable open-source dependency found by Aikido (issue 111)
Leaked secret closed in Aikido (issue 9876543)
SLA breached: code vulnerability (Aikido issue 9876543)
```

Zen attacks name the attack, whether Zen stopped it, the route and the service:

```
SQL injection not blocked on POST /api/orders in checkout-api (production)
Path traversal blocked on GET /files/:name in checkout-api (production)
Attack wave from 198.51.100.23 in checkout-api (production)
New outbound connection from checkout-api (production) to api.unknown-analytics.io:443
```

Titles are capped at 200 characters. The severity is not in the title, because a person can change it in Aikido. It is on the incident instead.

Use a [Title Remapper](../alerts/title-remapper.md) to change the title, for example to lead with the severity:

```handlebars
{{data.body.payload.severity}}: {{data.body.payload.type}} (issue {{data.body.payload.issue_id}})
```

## Severity

Spike reads Aikido's `severity` field and sets the incident's severity from it: `critical` and `high` become **SEV1**, `medium` **SEV2** and `low` **SEV3**. Zen events carry no severity. Spike does not set a priority from Aikido.

To change that, write an [alert rule](../alerts/alert-rules.md). Read more about [priority and severity](../incidents/priority-and-severity.md).

## Prerequisites

* An Aikido workspace, and an Aikido admin to add the webhook
* An Aikido Security integration in Spike and its webhook URL
* Nothing to open on your own network. Aikido calls out to Spike

## Step 1 — Create the integration in Spike

In Spike, go to **Integrations → Add integration → Aikido Security**, attach it to a service and an escalation policy, and copy the webhook URL. It looks like `https://hooks.spike.sh/<your-token>/push-events`.

{% content-ref url="create-integration-and-service-on-dashboard.md" %}
[create-integration-and-service-on-dashboard.md](create-integration-and-service-on-dashboard.md)
{% endcontent-ref %}

## Step 2 — Add the webhook in Aikido

1. In Aikido, open **Settings → Integrations** and scroll to **Webhooks** near the bottom of the page.
2. Add a webhook and paste the Spike URL.
3. Select the events. Select every `issue.*` event, and the `zen.*` events if you use Zen. `ci.gate.failed` is optional.

Aikido signs each request with an `X-Aikido-Webhook-Signature` header. Spike does not check it: the token in the webhook URL is what identifies your integration, so keep the URL private.

## Step 3 — Confirm it

Send a test from Aikido, or wait for the next scan. A new issue opens an incident in Spike titled with the issue's type and id.

Aikido counts any answer other than `200` as a failed delivery and retries it. Spike answers `200` to every Aikido event it stores, so a delivery is not sent twice.

## Payload reference

The documented `issue.open.created` body:

```json
{
  "event_type": "issue.open.created",
  "created_at": 1734400000,
  "dispatched_at": 1734400005,
  "workspace_id": 42,
  "payload": {
    "issue_id": 9876543,
    "type": "leaked_secret",
    "severity_score": 95,
    "severity": "critical",
    "status": "open"
  }
}
```

`type` is one of `open_source`, `leaked_secret`, `cloud`, `iac`, `sast`, `surface_monitoring` or `malware`. Spike titles any other type as a "Security issue".
