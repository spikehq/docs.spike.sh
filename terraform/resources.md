---
description: >-
  The Spike records the Terraform provider creates and owns: services, escalation policies, integrations, routing rules and their run order, webhooks and on-call schedules.
---

# Resources

A resource is a record Terraform creates, updates and owns. Each one belongs to a team: set `team_id` to the team's 24-character id, or omit it to use the provider's default team.

{% hint style="warning" %}
Destroying any of these, except `spike_alert_routing_rule_order`, archives it rather than deleting it, and the Spike API cannot undo an archive. Restore from the Spike dashboard. See [Destroying archives, it does not delete](README.md#destroying-archives-it-does-not-delete).
{% endhint %}

The full argument reference for every resource lives on the [Terraform Registry](https://registry.terraform.io/providers/spikehq/spike/latest/docs). This page is a tour of what each resource is for and how the pieces fit together.

## How the pieces fit

A typical setup connects four resources:

1. A **service** names a part of your system that incidents are attributed to.
2. An **escalation policy** decides who gets paged, how, and in what order.
3. An **integration** is where a monitoring tool sends alerts. It names one service and one escalation policy.
4. An **alert routing rule** changes incidents as they arrive, for example raising priority or routing after hours.

Reference ids between resources rather than pasting them. Terraform then creates records in the right order and destroys them in reverse.

## spike\_service

A service is a part of your system that incidents are attributed to, such as `Checkout API`. A service has no routing of its own. Routing is configured on the integration that names the service.

Key arguments:

* `name` (required): shown on incidents and in notifications.
* `description`, `team_id` (optional).

```terraform
resource "spike_service" "checkout" {
  name        = "Checkout API"
  description = "Card authorisation and capture for web and mobile checkout."
}
```

Changing `team_id` replaces the service. Because an integration left pointing at an archived service drops every event, add `lifecycle { create_before_destroy = true }` when you expect the team to change.

[Full reference](https://registry.terraform.io/providers/spikehq/spike/latest/docs/resources/service)

## spike\_escalation\_policy

An escalation policy decides who Spike pages for an incident, how, and in which order. Each step pages all of its targets at once. If nobody acknowledges, the next step fires after `escalate_after_minutes`. Integrations and alert routing rules point incidents at a policy by its id.

Key arguments:

* `name` (required).
* `steps` (required): an ordered list. Each step has `targets` and an optional `escalate_after_minutes`.
* Each target sets `via` (`phone`, `sms`, `email`, `whatsapp`, `telegram`, `push-notification`, `slack`, `msteams` or `discord`) and the field that goes with it, such as `user_id`, `oncall_schedule_id`, `channel_id` or `webhook_url`.
* `delay_minutes`, `description`, `archive_replacement_policy_id`, `team_id` (optional).

```terraform
resource "spike_escalation_policy" "checkout" {
  name = "Checkout primary"

  steps = [
    {
      escalate_after_minutes = 5
      targets = [
        { via = "push-notification", oncall_schedule_id = data.spike_oncall_schedule.payments_primary.id },
        { via = "slack", channel_id = "C0123ABCD", channel_name = "#checkout-alerts", mention = "here" },
      ]
    },
    {
      targets = [{ via = "phone", user_id = data.spike_user.ada.id }]
    },
  ]
}
```

{% hint style="info" %}
Set `escalate_after_minutes` to at least `1` on every step but the last. The Spike dashboard will not save a policy where an earlier step omits it or sets `0`, and Terraform then reports that as drift.
{% endhint %}

To let Terraform archive a policy that integrations or rules still use, set `archive_replacement_policy_id` to an active policy of the same team. Spike moves everything to that policy before archiving this one.

[Full reference](https://registry.terraform.io/providers/spikehq/spike/latest/docs/resources/escalation_policy)

## spike\_integration

An integration is where alerts enter Spike. A monitoring tool sends events to the integration's `webhook_url` (or, for the `email` type, to `email_address`), and Spike turns them into incidents on the integration's service, paged through its escalation policy.

Key arguments:

* `slug` (required): the integration type, such as `webhook`, `email`, `datadog` or `prometheus`. List the types with the `spike_integration_types` data source.
* `service_id` (required) and `escalation_policy_id` (required).
* `name`, `description`, `ack_timeout_minutes`, `repeat_escalation`, `auto_resolve`, `disable_incident_suppression`, `enabled`, `team_id` (optional).

```terraform
resource "spike_integration" "checkout_datadog" {
  slug                 = "datadog"
  name                 = "Checkout - Datadog monitors"
  service_id           = spike_service.checkout.id
  escalation_policy_id = spike_escalation_policy.checkout.id

  ack_timeout_minutes = 15
  repeat_escalation   = true

  auto_resolve = {
    after = 1
    unit  = "days"
  }
}
```

The `webhook_url`, `email_address` and `token` are read-only and sensitive: they embed a secret token that lets anyone create incidents. Read them back with `terraform output -raw`.

{% hint style="warning" %}
Changing `team_id` replaces the integration, and the replacement gets a new token and webhook URL. Give the monitoring tool the new `webhook_url` when that happens.
{% endhint %}

[Full reference](https://registry.terraform.io/providers/spikehq/spike/latest/docs/resources/integration)

## spike\_alert\_routing\_rule

An alert routing rule (called an *alert rule* in the dashboard) changes incidents as they arrive. When an incident from the integrations it covers matches its conditions, Spike runs its actions in order. See [Alert routing rules](../alerts/alert-rules.md) for how rules behave in Spike.

{% hint style="info" %}
Branches, `version`, RE2 checks and `spike_alert_routing_rule_order` require provider 0.3.0 or later.
{% endhint %}

A rule is written in one of two forms:

* **One branch:** top-level `condition_groups` and `actions`. A configuration written before branches existed keeps working and plans no change.
* **Branches:** `branches`, a list of 1 to 10 branches, each with its own `condition_groups` and `actions`. Spike checks them in order and runs the actions of the first branch that matches. `branches` can't be set together with the top-level `condition_groups` and `actions`.

Key arguments:

* `name` (required).
* `condition_groups` and `actions`, or `branches`. The rule (or branch) matches when any group matches, and a group matches when all of its conditions do.
* `integration_ids`, `service_ids`, `description`, `enabled`, `team_id` (optional).
* `version` (computed): the rule's version in Spike.

```terraform
resource "spike_alert_routing_rule" "checkout_triage" {
  name = "Checkout triage"

  branches = [
    {
      condition_groups = [
        {
          conditions = [
            { type = "incidentMessage", comparator = "contains", text = "checkout" },
            { type = "priority", priority = "p1" },
          ]
        },
      ]
      actions = [
        { type = "reassignIncident", user_id = data.spike_user.ada.id },
      ]
    },
    {
      condition_groups = [
        { conditions = [{ type = "incidentMessage", comparator = "regexMatch", text = "^checkout(-api)? " }] },
      ]
      actions = [{ type = "priority", priority = "p2" }]
    },
  ]
}
```

Omit `integration_ids` to cover every integration of the team. `service_ids` narrows the rule further and needs `integration_ids` alongside it.

Things to know about branches:

* Each branch has a computed `id` and `name`, read from Spike. Terraform never sets a branch name, so a name given in the dashboard is kept.
* If a rule has several branches in Spike, for example because someone added one in the dashboard, write it as `branches`. A configuration in the one-branch form is refused at plan time with a message saying so. Import reads such a rule as `branches`.
* A rule with several branches can't use `incidentSuppressed` or `suppressedInTimeframe`.
* You can't add a new else: a last branch that matches every incident (`allIncidents`). If the rule already ends with a branch that matches every incident in Spike, Terraform keeps it as the last branch. That includes a plain rule whose only condition is **Apply to all incidents**, so you can add branches above it. Keep that branch last in `branches`.

**Regex patterns are checked at plan time.** A `regexMatch` pattern must be one Spike's RE2 engine can run. Lookahead, lookbehind, backreferences, a repeat count above 1000 and inline flag groups such as `(?i)` are errors at plan time. Patterns match without regard to case. If an existing configuration uses one of these, rewrite the pattern before upgrading.

**Changes made outside Terraform.** Every update sends the `version` Terraform last read. If the rule was changed since, for example in the dashboard, Spike refuses the update, nothing is written, and Terraform reports **Alert routing rule changed outside Terraform**. Run `terraform apply` again without `-refresh=false`: the refresh reads the change, and the plan shows what applying your configuration would undo.

[Full reference](https://registry.terraform.io/providers/spikehq/spike/latest/docs/resources/alert_routing_rule)

## spike\_alert\_routing\_rule\_order

The order a team's alert routing rules run in. The first rule in `rule_ids` runs first. A team has one order, so the resource's id is the team's id.

Key arguments:

* `rule_ids` (required): every alert routing rule of the team, in the order they run. This includes rules made in the dashboard, by id. Leave out rules that other teams route into this team: they have no place in the list.
* `team_id` (optional): defaults to the provider's team.

```terraform
resource "spike_alert_routing_rule_order" "payments" {
  team_id = data.spike_team.payments.id

  rule_ids = [
    spike_alert_routing_rule.checkout_outage.id,
    spike_alert_routing_rule.checkout_triage.id,
    spike_alert_routing_rule.staging_quiet.id,
    # A rule made in the dashboard.
    "66a1f0c2e4b0a1b2c3d4e5f7",
  ]
}
```

* **Every rule, every time.** Spike orders all of a team's rules at once. If someone creates a rule outside Terraform, the next plan shows a change to `rule_ids`, and the apply stops until you add the rule to the list or archive it.
* **Destroying it only stops managing the order.** Nothing is archived. The rules keep running in the order they have.
* **Import** by the team's id: `terraform import spike_alert_routing_rule_order.payments <team_id>`. `rule_ids` is read from Spike.

[Full reference](https://registry.terraform.io/providers/spikehq/spike/latest/docs/resources/alert_routing_rule_order)

## spike\_outbound\_webhook

An outbound webhook is an HTTP endpoint Spike calls with incident details. It fires only when something triggers it: an alert routing rule or playbook action, a responder in Slack, Teams or the dashboard, or an on-call schedule's shift notifications. Reference its id from those.

Key arguments:

* `name` (required).
* `url` (required, sensitive).
* `method` (`GET` or `POST`, default `GET`), `content_type` (`json` or `url-encoded`, default `json`), `headers`, `description`, `team_id` (optional).

```terraform
resource "spike_outbound_webhook" "incident_relay" {
  name   = "Incident relay"
  url    = "https://automation.example.com/hooks/spike"
  method = "POST"

  headers = {
    Authorization = "Bearer ${var.relay_token}"
  }
}
```

Only a `POST` carries the incident as the request body. `headers` are sent with incident deliveries but not with shift notifications, and Spike stores their values in plain text, so protect your Terraform state.

[Full reference](https://registry.terraform.io/providers/spikehq/spike/latest/docs/resources/outbound_webhook)

## spike\_oncall\_schedule

An on-call schedule is one or more ordered rotation `layers` that decide who is on call at any moment. A later layer overrides an earlier one. Escalation policies page a schedule's current on-call person by referencing its id.

Key arguments:

* `name` (required).
* `layers` (required): each layer has `users` (in rotation order), a `rotation` (`length` and `unit`, with an optional `handoff` and `handoff_day`), and an optional `restriction` that limits it to certain hours.
* `timezone`, `team_id` (optional).

```terraform
resource "spike_oncall_schedule" "payments_primary" {
  name     = "Payments primary"
  timezone = "Europe/London"

  layers = [
    {
      users    = [data.spike_user.ada.id, data.spike_user.ben.id]
      rotation = { length = 1, unit = "weeks", handoff = "09:00", handoff_day = "monday" }
    },
    {
      users    = [data.spike_user.ada.id]
      rotation = { length = 1, unit = "days" }
      restriction = {
        type    = "weekly"
        windows = [{ from_day = "monday", from_time = "09:00", to_day = "friday", to_time = "18:00" }]
      }
    },
  ]
}
```

{% hint style="warning" %}
This resource needs two Spike API routes (`GET /on-calls/:id/config` and `DELETE /on-calls/:id`) that older deployments do not have yet. Against an older Spike API, reads and destroys fail with a clear "unknown route" error. Until the routes are available, reference a schedule you created in the dashboard with the [`spike_oncall_schedule` data source](data-sources.md#spike-oncall-schedule) instead.
{% endhint %}

Editing, adding or removing a layer makes Spike regenerate that layer's shifts, which pages whoever the layer currently has on call. Terraform warns which layers a plan will regenerate. Terraform cannot express rotation gaps or a layer with a fixed start or end date, so manage schedules that rely on those in the dashboard.

[Full reference](https://registry.terraform.io/providers/spikehq/spike/latest/docs/resources/oncall_schedule)

## Importing existing records

Every resource supports `terraform import`, so you can bring records you created in the dashboard under Terraform. Most import by id, which is the 24-character value at the end of the record's dashboard URL:

```bash
terraform import spike_service.checkout 6a1f0c2b9d8e7f6a5b4c3d2e
```

A few accept a `<team_id>/<id>` form or a counter for records in another team. The import syntax for each resource is on its registry page.
