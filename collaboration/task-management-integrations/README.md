---
description: "Create tickets, tasks, or issues in your project management tool — Jira, Linear, ClickUp, or Shortcut — directly from Spike incidents."
---

# Task management integrations

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td>Linear</td><td>Connect with Linear to create issues about incidents</td><td></td><td><a href="../../.gitbook/assets/Linear card cover (2).png">Linear card cover (2).png</a></td><td><a href="linear.md">linear.md</a></td></tr><tr><td>Jira</td><td>Supports Jira cloud to create tickets about incidents</td><td></td><td><a href="../../.gitbook/assets/Jira card cover.png">Jira card cover.png</a></td><td><a href="jira-cloud.md">jira-cloud.md</a></td></tr><tr><td>Shortcut</td><td>Shortcut connect enables creating tickets with all incident details</td><td></td><td><a href="../../.gitbook/assets/Shortcut card cover.png">Shortcut card cover.png</a></td><td><a href="shortcut.md">shortcut.md</a></td></tr><tr><td>ClickUp</td><td>ClickUp connection helps add incidents to your workspace</td><td></td><td><a href="../../.gitbook/assets/ClickUp card cover.png">ClickUp card cover.png</a></td><td><a href="clickup.md">clickup.md</a></td></tr><tr><td>Jira (self-hosted)</td><td>Create tickets from incidents on self-hosted Jira</td><td></td><td><a href="../../.gitbook/assets/Jira (self-hosted) card cover.png">Jira (self-hosted) card cover.png</a></td><td><a href="jira-server-self-hosted.md">jira-server-self-hosted.md</a></td></tr></tbody></table>

Some incidents need more than an immediate fix. Task management integrations let you create tickets directly from Spike incidents for follow-up work like root cause analysis or longer-term planning.

## FAQs

### Who can create tickets from incidents?

Anyone on your team can create tickets from incidents. Access is not restricted to admins.

### Are these integrations bi-directional?

[Jira Cloud](jira-cloud.md), through the Spike for Jira app, syncs status and priority both ways and posts incident updates as Jira comments. [Linear](linear.md) also syncs status and comments back to Spike. ClickUp, Shortcut and Jira (self-hosted) only send incident data to your tool. Updates made there don't sync back to Spike.

### Privacy

For ClickUp, Shortcut and Jira (self-hosted), Spike doesn't read data from your project management platform, including user, task or project info. Spike only sends incident data. Jira Cloud and Linear read the linked tickets to keep them in sync. See [Jira Cloud privacy](jira-cloud.md#privacy).

{% hint style="info" %}
More integrations are planned. Email [support@spike.sh](mailto:support@spike.sh) to request one.
{% endhint %}
