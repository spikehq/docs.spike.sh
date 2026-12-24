---
description: "Alert routing rules act on incidents as they arrive. Rules run top to bottom, and each rule can have IF and ELSE IF branches."
---

# Alert routing rules

Alert routing rules act on incidents as they arrive. A rule checks its conditions, and when they match, it runs its actions: set the priority, page people, change the escalation policy, ignore the incident, and more.

<figure><img src="../.gitbook/assets/alert_config.svg" alt="Example alert routing rule in Spike"><figcaption><p>An example alert routing rule with conditions and actions.</p></figcaption></figure>

<!-- screenshot: the rule page showing a rule with an IF branch and an ELSE IF branch, the "Add else if" button below them -->

{% hint style="info" %}
Not sure where to start? Spike offers alert routing rule templates with pre-built configurations.
{% endhint %}

## Create a rule

1. Go to **Automation** > **Alert routing** and click **New route**.
2. Give the rule a name.
3. Under **Applies to**, choose **All integrations**, or **Custom integrations/services** to pick the ones the rule covers.
4. Add one or more [conditions](#conditions).
5. Add one or more [actions](#actions).
6. Save the rule.

A rule acts only on incidents from the integrations and services it applies to. Use the switch on the rule to turn it off without deleting it.

## How rules run

When an incident arrives, Spike checks every enabled rule that applies to its integration or service. Every rule that matches runs its actions.

Once you have [set the run order](#change-the-run-order), it decides which rule wins when two rules change the same thing:

* If two rules set the priority, the severity or the escalation policy, the rule lower in the list wins.
* If two rules change the integration or route the incident to another team, the rule higher in the list wins.

### Change the run order

On the **Alert routing** list, the number beside each rule is its place in the run order. To move a rule:

* Drag it by its handle.
* Or focus the handle, press Space, move the rule with the up and down arrow keys, and press Space again to drop it.
* Or open the rule's **⋯** menu and choose **Move up**, **Move down**, **Move to top** or **Move to bottom**.
* Or press Option (Alt) with the up or down arrow key on the focused rule.

Once you change the order, rules run in the order shown. A new rule goes to the bottom of the list.

You can't change the order while a search or filter narrows the list, if you don't have permission to edit rules, or while one of the team's rules belongs to more than one team.

Rules that another team routes into yours are listed under **Routed in from other teams**. They are not part of your team's run order.

<!-- screenshot: the Alert routing list with position numbers and drag handles, and the ⋯ menu open on Move up / Move down / Move to top / Move to bottom -->

## Branches: IF and ELSE IF

A rule can do different things for different incidents. Each set of conditions and actions is a branch. The first branch is the **IF**, and each branch you add below it is an **ELSE IF**.

* Spike checks a rule's branches from top to bottom and runs only the first branch that matches. If no branch matches, the rule does nothing.
* Once a branch has run for an incident, the incident stays on that branch. Later alerts that join the open incident don't move it to another branch.
* A rule can have up to 10 branches.

For example, one rule for your payments integration could say:

* **IF** the title contains `database`, change the escalation policy to *Database on-call*.
* **ELSE IF** the priority is P1, page the Payments on-call schedule.

An incident with "database" in its title takes only the first branch, even if it is also P1.

### Add, move and remove branches

* To add a branch, open the rule and click **Add else if**.
* To move a branch, drag it by its **IF** or **ELSE IF** label, or press Option (Alt) with the up or down arrow key inside it.
* To remove a branch, click the bin icon on it. A rule with a single branch has no bin: delete the rule instead.

Changes to branches are saved when you click **Save**.

### What a rule with several branches can't use

Spike picks a rule's branch when the alert arrives. Some conditions can only be known later, so a rule with two or more branches can't use them:

* **Incident suppressed**
* **Incident suppressed within a timeframe**
* **Incident tags**

**Apply to all incidents** isn't offered in a rule with several branches either. To use one of these conditions, keep it in a rule with a single branch.

### Rules that already have an ELSE

You can't add an ELSE branch. A rule that already has one shows it last, as **When nothing above matches**. It runs when no branch above it matches. You can remove it, but you can't give it conditions.

If a branch that matches every incident sits above other branches, the branches below it are marked **Never runs**. Move that branch to the bottom, or change its conditions.

## Conditions

Each condition is true or false for an incident. Join a branch's conditions with **AND** to require all of them, or with **OR** to require any one of them. A branch uses one or the other, not both. Rules saved earlier with both keep working.

Text comparisons ignore upper and lower case.

### Incident title

True if the title starts with, ends with, contains, does not contain, equals, does not equal, or is a regex match for the text you enter. See [Regex match](#regex-match).

### Incident payload/details

True if the value of a key in the incident's payload matches the text you enter. Use dots for a nested key, for example `labels.severity` or `alerts[0].status`.

It takes the same comparisons as the title, plus greater than, less than, greater than or equal to, and less than or equal to for numbers. Numbers can have up to 5 decimal places.

### Custom field

True if one of the incident's custom fields equals, does not equal, contains, or is a regex match for a value, or is empty or not empty. Values set by rules higher in the list count. [Learn more about custom fields](../incidents/custom-fields.md)

### Incident repeated

True if the incident has reopened at least the number of times you set. Each time a resolved incident reopens counts as one repeat.

### Incident repeated within a timeframe

True if the incident has reopened at least the number of times you set in the last few minutes.

### Incident suppressed

True if at least the number of duplicate alerts you set have been added to the open incident. Spike checks this as each duplicate arrives.

### Incident suppressed within a timeframe

True if at least the number of duplicate alerts you set were added to the open incident in the last few minutes.

### Priority

True if the incident has the priority you pick, from the alert or set by a rule higher in the list. [Learn more about priority](../incidents/priority-and-severity.md#priority)

### Severity

True if the incident has the severity you pick, from the alert or set by a rule higher in the list. [Learn more about severity](../incidents/priority-and-severity.md#severity)

### Incident tags

With **contains**, true if the incident has any of the tags you pick. With **does not contain**, true if it has none of them. Tags added by rules higher in the list count. [Learn more about incident tags](../incidents/incident-tags.md)

### Time of day

True if the incident triggers between the start and end times you set, in the timezone you pick.

### Day of the week

True if the incident triggers on one of the days you pick, in the timezone you pick. A day starts at 12:00 AM.

### People on call

True if the number of people on call right now is exactly, not exactly, more than, fewer than, at least, or at most the number you set. Count one schedule, or every schedule in a team. "Exactly 0" means nobody is on call.

### A specific person is on call

True while the person you pick is on call, or is not on call. Check anywhere in the organization, or in one schedule.

### On call is an override

True while the current shift on a schedule is an [override](../oncall-schedules/override-an-on-call.md), meaning somebody is covering for the person whose shift it is.

### On-call schedule is on a break

True while a break [pauses the schedule's rotation](../oncall-schedules/pause-the-rotation.md), even if somebody added an override to cover it.

### Apply to all incidents

True for every incident. Use it when the actions should always run.

{% hint style="warning" %}
On-call conditions check the schedule, not the incident. While one is true, a rule that applies to **All integrations** acts on every incident from every integration. Choose the integrations the rule should cover.
{% endhint %}

### Regex match

Incident title, Incident payload/details and Custom field can match a regular expression.

* Patterns use [RE2 syntax](https://github.com/google/re2/wiki/Syntax). Matching ignores upper and lower case.
* RE2 doesn't support lookahead (`(?=`, `(?!`), lookbehind (`(?<=`, `(?<!`), backreferences (`\1`, `\k<name>`), or a repeat count above 1000 (such as `{1001}`).
* Spike won't save a rule whose pattern isn't valid or uses one of these.
* A rule saved earlier with such a pattern still runs, but Spike skips that condition and treats it as not met. The incident's activity says that the rule skipped a condition and why. Edit the pattern to fix it.

## Actions

Each branch runs its actions when its conditions match.

### Add as responder

Adds a person, or the current on-call of another team's schedule, as a responder to the incident. Picking someone from another team shares the incident with that team.

### Page people

Pages the people or on-call schedules you pick, or everyone in your organization. Paging alerts them but doesn't add them as responders. Paging someone from another team shares the incident with that team. [Learn more about paging people](../incidents/paging-people.md)

### Ignore incident

Stops the incident from being created. No alerts are sent and the incident doesn't appear on the dashboard.

### Acknowledge incident

Creates the incident as acknowledged. No alerts are sent unless you tick **Send alert anyway**.

### Resolve incident

Creates the incident as resolved. No alerts are sent unless you tick **Send alert anyway**.

### Mark priority

Sets the incident's priority. [Learn more about priority](../incidents/priority-and-severity.md#priority)

### Mark severity

Sets the incident's severity. [Learn more about severity](../incidents/priority-and-severity.md#severity)

### Add tags

Adds the tags you pick to the incident. Pick existing tags or type a name to create one. [Learn more about incident tags](../incidents/incident-tags.md)

### Remove tags

Takes the tags you pick off the incident. [Learn more about incident tags](../incidents/incident-tags.md)

### Set custom fields

Writes key and value pairs to the incident's custom fields. A key the incident already has gets the new value. Values are fixed text, or people and on-call schedules you pick. A schedule becomes whoever is on call when the rule runs. [Learn more about custom fields](../incidents/custom-fields.md)

### Change escalation policy

Replaces the incident's escalation policy with the one you pick. Use it to send high-priority incidents to a wider policy.

### Change integration

Moves the incident to another integration in the same team, so it uses that integration's escalation policy and alert rules. The rule's other actions, such as acknowledge or resolve, still run.

For example, an incident arrives on your API integration. If the title contains "payments", the rule moves it to the Payments integration, and the payments team is alerted instead.

Pair this with **Incident suppressed** or **Incident suppressed within a timeframe** to move an incident that keeps repeating.

### Trigger outbound webhook

Calls the outbound webhook you pick.

### Resolve incident by timer

Resolves the incident after the time you set, in minutes, hours or days, up to one year. [Learn more about Resolve by Timer](../incidents/resolve-timer.md)

### Route to other team

Turn on **Route to other team** to send the incident to another team. Pick the destination team and the integration the incident arrives on there. The destination team's alert rules then apply.

* A branch can route to only one other team.
* Only **Mark priority**, **Mark severity**, **Add tags** and **Set custom fields** can run alongside it. They travel with the incident to the other team.
* A branch can't both route to another team and change the integration.

## See which rule applied

The incident's activity shows each alert rule that applied to it. For a rule with several branches, it also says which branch ran, for example "Alert rule Payments applied · else if 2".

## When someone else saved the rule first

If someone else saved the rule while you were editing it, Spike doesn't overwrite their changes. Saving shows **Reload rule** instead. Click it to load their version, then make your changes again.

## Manage rules as code

You can manage rules, their branches and the run order with the [Terraform provider](../terraform/resources.md) and the [remote MCP server](../mcp/remote-mcp-server.md).
