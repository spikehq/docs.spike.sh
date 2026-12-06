---
description: "Schedule Out of office to pause your alerts, and choose what happens to your on-call shifts — leave them, offload them to a colleague, or skip them so the rotation carries on without you."
---
<figure><img src="../../.gitbook/assets/alerts/alerts-out-of-office-cover-1.png" alt="Out of office mode in Spike"><figcaption><p>Schedule Out of office and choose what happens to your on-call shifts.</p></figcaption></figure>

# Out of office
Heading out of the office? Schedule **Out of office** — instantly or ahead of time — and Spike stops sending you alerts for those dates. An email goes to the admins in your organisation, so everyone knows you're away.

The part that needs a decision is your on-call shifts. If you're on a rotation and you're away for two weeks, those shifts have to go somewhere. Spike gives you three answers, and you pick one when you schedule the absence.

## What happens to your on-call shifts

The **On-call shifts** section of the dialog has three options. **Do nothing** is the default, and it is what every absence already in your organisation does — a team that ignores the new options sees no change at all.

| Option | What happens |
| --- | --- |
| **Do nothing** | The shifts stay as they are. No alerts go out during the absence and nobody takes them over. |
| **Skip them and pass to the next person** | The slot comes out of the rotation for those dates, so the next person's turn comes earlier. The rotation closes up over everybody who is present. |
| **Offload them to someone else** | One stand-in covers every shift in the window, and is paged for them. |

{% hint style="info" %}
**Offload** when one person has agreed to pick up your week. **Skip** when you'd rather your turns spread across the team than land on a single colleague.
{% endhint %}

## Skip them and pass to the next person

When you skip, Spike takes your place out of the rotation and re-phases it over whoever is around. You are not on call on any of those days, and nothing outside the dates moves.

### A worked example

Aditi, Ben, Chen and Daman share a daily rotation. Chen is out of office from the 10th to the 15th.

| | 10th | 11th | 12th | 13th | 14th | 15th | 16th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Before** | Chen | Daman | Aditi | Ben | Chen | Daman | Aditi |
| **With Chen skipping** | **Daman** | **Aditi** | **Ben** | **Daman** | **Aditi** | **Ben** | Aditi |

Three things worth drawing out:

- **Chen is never on call on any of those days.** That is the guarantee.
- **The load spreads.** Chen's two turns don't both land on Daman — they redistribute across everybody present. Inside the absence the rotation is Aditi, Ben and Daman, three people instead of four.
- **Nothing outside the dates moves.** From the 16th the rotation is back exactly where it always was, and nothing in the past is rewritten.

## Offload them to someone else

Name a team member and Spike reroutes your on-call shifts and your incident alerts to them. There's nothing to do by hand — no moving members around the schedule, no overrides. The calendar shows them on your shifts, and they are the ones who get paged.

Pick **Do nothing** to clear a stand-in you've already named.

## Set up

{% tabs %}
{% tab title="From settings on Desktop" %}
* Navigate to `Your account settings` ([Dashboard link](https://app.spike.sh/settings/personal-modes#vacation-mode))
* Click `Modes`
* Scroll down to **Out of office**
{% endtab %}
{% tab title="From the header on Desktop" %}
* From the header, click `Select a mode`
* Select **Out of office** from the dropdown
{% endtab %}
{% endtabs %}

Either way you get the **Schedule Out of Office** dialog:

<figure><img src="../../.gitbook/assets/alerts/alerts-out-of-office-schedule-dialog-1.png" alt="The Schedule Out of Office dialog, with the member, dates and times, and the three On-call shifts options"><figcaption><p>Pick the dates, then choose what happens to your on-call shifts.</p></figcaption></figure>

- **Select member:** yourself. Admins can pick anybody in the organisation.
- **Starts on** and **Start time**, **Ends on** and **End time:** the window you're away for. The absence runs from the start date and time to the end date and time, so a half day off is as easy as a fortnight.
- **On-call shifts:** **Do nothing**, **Skip them and pass to the next person**, or **Offload them to someone else**. Offloading asks you for the stand-in.

Click **Schedule Out of Office** to save, or press `⌘` `↵`.

While you're away, the header says you're out of office at all times, with the dates and how long the absence lasts.

## Change your mind

The choice isn't fixed when you save it. Open the **Out of office** list in your [account settings](https://app.spike.sh/settings/personal-modes#vacation-mode), click the pencil next to an absence and pick something else. The list also shows who added each absence.

You can change your own absences. Admins can change anybody's.

Changes take effect immediately. If the absence is already running, Spike hands over the shift that is running now — you don't wait for the next handover.

## Where your team sees it

- **The on-call calendar.** A shift the rotation moved is marked, and names who is away. A shift somebody is covering shows the covering person's name first.
- **Everywhere Spike answers "who is on call".** Schedule pages, upcoming shifts, [calendar feed subscriptions](../../oncall-schedules/calendar-sync-for-oncall/README.md), [shift reminders](../../oncall-schedules/shift-reminders.md) and the alerts themselves all agree.
- **The override dialog.** The picker marks anybody who is out of office over the dates you've chosen, so you don't hand a shift to someone who is away.
- **The incident paging picker.** Absent members are marked **Out of office**.
- **Audit log.** Every out of office change is recorded under **Settings → Audit log**, including the shift choice and what it changed from.
- **Mobile push.** You get a notification when your absence is created, updated or cancelled, and when it starts, saying what happened to your shifts.

## Rules and edge cases

- **A whole shift goes, never part of one.** If your absence starts in the middle of somebody's shift, the entire shift goes to the rotation rather than handing over mid-shift. Being relieved slightly early is deliberate; being on call for the first hours of your holiday is not.
- **Two people away at once.** When two absences overlap, the rotation for the overlapping stretch runs over the people who are present for all of it. Absences that don't overlap stay independent.
- **Everybody away.** If every person on a layer is away, nobody from that layer is on call for those dates, and the next step of the [escalation policy](../../escalations/introduction-to-escalations.md) takes over. Plan for this before a team-wide holiday — or [pause the rotation](../../oncall-schedules/pause-the-rotation.md) instead, which is built for it.
- **A schedule with one person.** There's nobody to redistribute to, so skipping changes nothing on the calendar. The absence still silences their alarms.
- **Overrides are separate.** An [override](../../oncall-schedules/override-an-on-call.md) names one person covering a specific window. Skipping doesn't change an override, and you can still override a shift the rotation moved.
- **Several people on call at once.** On a layer that puts more than one person on call, the rotation runs over the reduced set in the same way. The absent person never appears.

## FAQs

### Does out of office stop my alerts as well?

Yes, all three choices do. Spike doesn't send you alerts while you're away, whatever you pick for your shifts.

### Is skipping the same as pausing the rotation?

No. **Skip them and pass to the next person** takes one person out for their dates and the rotation carries on over everybody else. [Pausing the rotation](../../oncall-schedules/pause-the-rotation.md) stops the whole schedule — nobody is on call — and is what you want for a holiday the whole team takes together.

### Who is covering my shift when I skip?

Nobody in particular, and that's the point. The rotation re-phases over everybody present, so the person holding a moved shift isn't necessarily the one who would have followed you. The calendar says who is away and that the rotation adjusted, rather than naming a stand-in.

### Will my team be told that their shifts moved?

Not yet. When you skip, other people's shifts change and Spike doesn't notify them. Tell your team, or point them at the on-call calendar, which shows the adjusted shifts and who is away.

### Can I schedule an absence for someone else?

Admins can add and edit out of office for anybody in the organisation. Members can manage their own.

### Does the choice apply to every schedule I'm on?

Yes. The absence applies everywhere you're on call, across every schedule and layer that includes you.

## Explore
<table data-view="cards">
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th data-hidden data-card-target data-type="content-ref"></th>
      <th data-hidden data-card-cover data-type="files"></th>
    </tr>
  </thead>
  <tbody>
  <tr>
      <td><strong>Resolved incident alerts</strong></td>
      <td>Alerts when incidents are resolved</td>
      <td><a href="resolved-incident-alerts.md">Resolved incident alerts</a></td>
      <td><a href="../../.gitbook/assets/personal-alerts-management/thumbnail-resolved-alerts.png">thumbnail-resolved-alerts.png</a></td>
    </tr>
    <tr>
      <td><strong>During office hours</strong></td>
      <td>Custom routing of alerts during office hours</td>
      <td><a href="during-office-hours.md">During office hours</a></td>
      <td><a href="../../.gitbook/assets/personal-alerts-management/thumbnail-office-hours.png">thumbnail-resolved-alerts.png</a></td>
    </tr>
  </tbody>
</table>
