---
description: >-
  Add key-value custom fields to an incident, like the customer, a bridge number or an incident commander. Set and match them with rules and Playbooks.
---

# Custom fields

<figure><img src="../.gitbook/assets/incidents/custom-fields-strip.png" alt="Custom fields (3) section open on an incident, with customer, incident commander as a person pill and bridge phone as a phone link"><figcaption><p>Custom fields show below Payload on the incident page.</p></figcaption></figure>

Custom fields hold the facts about an incident that the alert does not carry. Each field is a key and a value, like `customer` with `Northwind Traders`, or `bridge phone` with a number to dial.

## Overview

You add custom fields by hand on the incident page. Alert routing rules and Playbooks can set them and match on them. This page covers:

* [How fields work](#how-fields-work)
* [Add and edit fields](#add-and-edit-fields)
* [Pick people or on-call schedules](#pick-people-or-on-call-schedules)
* [See fields on an incident](#see-fields-on-an-incident)
* [Set and match fields automatically](#set-and-match-fields-automatically)
* [Troubleshooting](#troubleshooting)

---

## How fields work

* **Key:** 1 to 50 characters. Spike trims spaces at both ends and stores the key in lower case. A key is unique on the incident.
* **Value:** text of up to 500 characters. A value can be empty, and it can have several lines.
* An incident can have any number of fields.

---

## Add and edit fields

You can open the **Custom fields** dialog in three ways:

* Click **+ Add** beside the links under **Payload**, then choose **Custom field**.
* Press `⌘K` (or `Ctrl+K`) and choose **Add custom field**.
* Click the pencil, **Edit custom fields**, on the **Custom fields** section.

<figure><img src="../.gitbook/assets/incidents/custom-fields-add-menu.png" alt="The Add menu under Payload, open, with the items Link and Custom field"><figcaption><p>Click + Add and choose Custom field.</p></figcaption></figure>

In the dialog:

1. Type a key in the **Key** column and a value in the **Value** column.
2. To add a row, click **Add field** or press `Enter`. Press `Shift+Enter` to start a new line in a value.
3. Click **Save fields**, or press `⌘+Enter` (or `Ctrl+Enter`). Spike shows **Custom fields saved**.

<figure><img src="../.gitbook/assets/incidents/custom-fields-dialog.png" alt="Custom fields dialog with three rows: customer Northwind Traders, incident commander Ana Oliveira picked as a person, and bridge phone"><figcaption><p>The Custom fields dialog, with one value picked from people.</p></figcaption></figure>

To remove a field, click the bin icon at the end of its row (**Remove field** with the key), then save.

To remove every field, click **Delete**. Spike asks **Delete all N fields?** with "This removes every custom field from this incident." Confirm with **Delete**.

If you close the dialog with `Esc`, a click outside or **×**, Spike keeps your unsaved edits. They come back the next time you open the dialog. **Cancel** closes the dialog and discards them.

{% hint style="info" %}
If someone else, a rule or a Playbook changes the fields while your dialog is open, Spike does not overwrite them. It shows "These fields changed elsewhere while you were editing. The latest values are shown. Check them and save again."
{% endhint %}

### Who can edit fields

Editing needs permission to act on incidents. A Viewer can see the fields and copy them as JSON, but cannot add, edit or delete them.

### Activity log

Each change appears in the incident's activity log, like "Ana Oliveira set custom field customer with value Northwind Traders". A change made by an alert routing rule or a Playbook names the rule or the Playbook.

---

## Pick people or on-call schedules

A value can name people and on-call schedules in place of text. In an empty **Value** cell, click **Pick a person or on-call schedule** (the person icon). Search people or on-call schedules, then tick up to 10 picks, people and schedules together. Click **Done**.

On the incident, a picked schedule becomes whoever is on call on that schedule when you click **Done**. Spike keeps those people in the field.

On the incident page, picked people show as pills. Click a pill to see the person and page them. A picked schedule shows who was on call when the field was set.

---

## See fields on an incident

The **Custom fields (n)** section sits below **Payload** and the links. It starts folded. It opens by itself when the incident gets its first fields. An incident with no fields does not show the section.

* Click the heading to open or fold it.
* The pencil, **Edit custom fields**, opens the dialog. It shows while the section is open, for people who can edit.
* **Copy fields as JSON** copies all fields as one JSON object. Anyone who can see the incident can use it.
* Click a key or a text value to copy it.
* A phone number that starts with `+` becomes a link you can tap to call.

---

## Set and match fields automatically

[Alert routing rules](../alerts/alert-rules.md) and [Playbooks](../playbooks/actions-in-playbooks.md) both have a **Set custom fields** action and a **Custom field** condition.

### Set custom fields action

Add **Key** and **Value** rows. Click **+ Add field** for more rows. The action writes these key-value pairs to the incident when the rule or Playbook runs. A key that the incident already has gets the new value.

Values are fixed text, or picks from people and on-call schedules. A picked schedule becomes whoever is on call when the rule or Playbook runs.

<figure><img src="../.gitbook/assets/incidents/custom-fields-alert-routing-rule.png" alt="Alert routing rule with the condition Incident title contains checkout and a Set custom fields action with runbook, service owner and slack channel"><figcaption><p>An alert routing rule that sets three custom fields.</p></figcaption></figure>

When several alert routing rules set the same key, the rule that runs last wins. Rules run in the order the alert routing list shows. See [How rules run](../alerts/alert-rules.md#how-rules-run). When an alert routing rule and a Playbook set the same key, the one that writes last wins. A rule that runs again, for example on a reopened incident, overwrites a value that a person typed.

### Custom field condition

The condition has three parts: **Key**, an operator and **Value**.

| Operator | Matches when |
| --- | --- |
| **equals** | The incident has the field, and its value equals the value you enter. |
| **does not equal** | The incident has no such field, or its value is different. |
| **contains** | The incident has the field, and its value contains the text you enter. |
| **regex match** | The incident has the field, and its value matches the regular expression. |
| **is empty** | The incident has no such field, or its value is blank and it names no people or schedules. |
| **is not empty** | The field has a value, or it names people or schedules. |

Spike ignores upper and lower case and the spaces at both ends of the value. **regex match** is case-insensitive too.

<figure><img src="../.gitbook/assets/incidents/custom-fields-condition.png" alt="Alert routing rule with the condition Custom field region equals eu-west-1 and the action Mark priority P1"><figcaption><p>A Custom field condition in an alert routing rule.</p></figcaption></figure>

You can also pick people and on-call schedules as the value. Then only **equals** and **does not equal** work. **equals** matches when the field picked exactly the same people and schedules, in any order. Spike compares the picks themselves, not their names. A field set as plain text never equals a pick.

---

## Troubleshooting

| You see | What it means | Fix |
| --- | --- | --- |
| "Add a key, or remove this row." | A row has a value but no key. | Type a key, or remove the row. |
| "“key” is already used on this incident." | Two rows have the same key. Keys ignore case. | Change one of the keys. |
| "Keep the key to 50 characters or fewer." | The key is too long. | Use a shorter key. |
| "Keep the value to 500 characters or fewer." | The value is too long. | Shorten the value. |
| No **Custom field** item in the **+ Add** menu | You do not have permission to act on incidents. | Ask an admin for a role that can act on incidents. |

---

## FAQs

### Can a field be a checkbox, a number or a date?

No. Every value is text, or a pick of people and on-call schedules.

### Do custom fields change who gets alerted?

No. A field alone alerts nobody. Use a **Custom field** condition in an alert routing rule or a Playbook to act on it.

### Still stuck?

Write to [support@spike.sh](mailto:support@spike.sh).
