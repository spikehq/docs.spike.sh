---
description: >-
  Tag incidents to group and find them. Add tags by hand or with alert routing rules and Playbooks, and filter the incident list by tag.
---

# Incident tags

<figure><img src="../.gitbook/assets/incidents/incident-tags-tags-box.png" alt="Properties and Tags boxes in the right rail of an incident, with the tags production, payments and eu-west-1 and the Add tag button"><figcaption><p>The Tags box sits under Properties on the incident page.</p></figcaption></figure>

Tags are short labels on an incident, like `production`, `payments` or `eu-west-1`. Use them to group incidents and to find them again later.

## Overview

Tags are shared across your organisation. A tag that one team creates is there for every team to use. This page covers:

* [How tag names work](#how-tag-names-work)
* [Add and remove tags](#add-and-remove-tags)
* [Find incidents by tag](#find-incidents-by-tag)
* [Tag incidents automatically](#tag-incidents-automatically)
* [Troubleshooting](#troubleshooting)

---

## How tag names work

* A tag name has 1 to 50 characters.
* Spike trims spaces at both ends and turns runs of spaces into one space.
* Spike stores the name in lower case. `Prod` and `prod` are the same tag.
* A name is unique in your organisation. Typing the name of a tag that exists picks that tag.
* Spike picks the colour of a new tag. You cannot change it.
* An incident can hold at most 150 tags. Your organisation has no limit.

There is no page to rename or delete tags. A tag that no incident uses stays in your organisation, and you can pick it again.

---

## Add and remove tags

Open an incident. The **Tags** box is in the right rail, under **Properties**. Click the **Tags** heading to fold or unfold the box.

1. Click **+ Add tag**, or press `T`.
2. Type in **Search or create a tag…** to find a tag.
3. Click a tag to add it. Spike saves the change at once, and the picker stays open so you can pick more.
4. Press `Esc` or click outside the picker to close it.

<figure><img src="../.gitbook/assets/incidents/incident-tags-picker.png" alt="Tag picker open beside the Tags box, with production, payments and eu-west-1 ticked and database and customer-facing below"><figcaption><p>The picker shows the tags on the incident, ticked, and suggestions under them.</p></figcaption></figure>

With nothing typed, the picker shows the tags on the incident, ticked, and your organisation's most-used tags. Click a ticked tag to remove it.

To create a tag, type a name that no tag has. Then click **Create tag “name”**. Spike creates the tag and adds it to the incident.

<figure><img src="../.gitbook/assets/incidents/incident-tags-picker-create.png" alt="Tag picker with checkout typed in the search box and the option Create tag checkout"><figcaption><p>Type a new name and click Create tag.</p></figcaption></figure>

To remove a tag without the picker, move the pointer over its chip and click **×**.

Click a chip to open the incident list, filtered by that tag.

### The keyboard shortcut

Press `T` on an incident to open the picker. The shortcut does not work while you type in a text field or while a dialog is open. The keyboard shortcuts overlay lists it under **On an incident**.

### Who can change tags

Anyone with permission to act on incidents can add and remove tags. A Viewer sees the chips and can click them to filter the list, but sees no **×**, no **+ Add tag** and no `T` shortcut. When an incident has no tags, a Viewer does not see the **Tags** box.

### Activity log

The incident's activity log records each change: who added or removed which tags. A change made by an alert routing rule or a Playbook names the rule or the Playbook.

---

## Find incidents by tag

Each row in the incident list shows up to five tags. When an incident has more, the row shows `+N` after the fifth tag.

To filter the list by tag:

1. Open **Incidents** and click the filter button.
2. Choose **Tags** and pick one or more tags.

The list shows incidents that have any of the tags you pick. The filter is saved in the URL as `?tags=<id>`, so you can share the filtered list. A filter for a tag that no longer exists shows **Unknown tag**.

<figure><img src="../.gitbook/assets/incidents/incident-tags-list-filtered.png" alt="Incident list filtered by Tags · production, with tag chips on each row and +1 on a row with six tags"><figcaption><p>The incident list filtered by the production tag.</p></figcaption></figure>

You can also click a tag chip on a row, or on the incident page, to filter the list by that tag.

---

## Tag incidents automatically

[Alert routing rules](../alerts/alert-rules.md) and [Playbooks](../playbooks/actions-in-playbooks.md) can add and remove tags.

| Action | Field | What it does |
| --- | --- | --- |
| **Add tags** | **Tags to add** | Adds the tags you pick to the incident when the rule or Playbook runs. Type a new name to create a tag. |
| **Remove tags** | **Tags to remove** | Takes the tags you pick off the incident. |

Alert routing rules also have the condition **Incident tags**, with **Tags to match**:

* **contains** matches when the incident has any of the tags you pick.
* **does not contain** matches when the incident has none of them.

Playbooks do not have the **Incident tags** condition.

<figure><img src="../.gitbook/assets/incidents/incident-tags-alert-routing-rule.png" alt="Alert routing rule with the condition Incident tags contains payments and the action Add tags customer-facing"><figcaption><p>An alert routing rule that adds customer-facing to every incident tagged payments.</p></figcaption></figure>

The **Incident tags** condition reads the tags after the incident is created. It also sees tags that an earlier rule in the same run added or removed.

When an alert routing rule routes an incident to another team, the tags that rule adds go with the incident to that team. **Add tags** is one of the actions you can use together with **Route to other team**.

---

## Troubleshooting

| You see | What it means | Fix |
| --- | --- | --- |
| "An incident can have at most 150 tags." | The incident already has 150 tags. | Remove a tag first. |
| "A tag name can be at most 50 characters." | The name you typed is too long. | Use a shorter name. |
| No **+ Add tag** on the incident | You do not have permission to act on incidents. | Ask an admin for a role that can act on incidents. |
| **Unknown tag** in the list filter | The filter names a tag that does not exist. | Clear the filter and pick the tag again. |

---

## FAQs

### Can I change the colour of a tag?

No. Spike picks a colour when the tag is created.

### Can I rename or delete a tag?

No. A tag that no incident uses stays in your organisation.

### Are tags shared between teams?

Yes. Tags belong to your organisation, so every team picks from the same tags.

### Still stuck?

Write to [support@spike.sh](mailto:support@spike.sh).
