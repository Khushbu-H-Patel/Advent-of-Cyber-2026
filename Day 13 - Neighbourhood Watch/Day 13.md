# Day 13: Neighbourhood Watch

**Room:** https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1

## Objectives

- Explain what a Security Operations Centre (SOC) does.
- Describe how a Security Information and Event Management (SIEM) system collects logs from across a network and turns them into alerts.
- Recognise host and network log sources.
- Describe the difference between an event, a log, an alert and an incident.
- Identify the source and destination in a simple network record.
- Weigh an alert against its supporting context.
- Decide when suspicious activity should be escalated, and write a clear hand-off.

---

## Task 1 - The Town Goes Dark

I opened the **Wareville Watch** site with the **View Site** button, clicked **Begin the patrol**, and read the normal event shown in the **Investigation Console**.

**Q:** Which device started the normal connection?

**A:** `SCHOOL-LAPTOP-03`

**Q:** Where was the connection going?

**A:** `school.wareville.local`

The **source** is where the activity starts and the **destination** is where it was going.

![Normal event: source SCHOOL-LAPTOP-03, destination school.wareville.local](screenshots/1-normal-event.png)

---

## Task 2 - How a SIEM Works

**Q:** What is the platform that collects logs from across the network and applies detection rules to them?

**A:** `SIEM`

**Q:** Logs that come from a device itself, such as a laptop or server, are which kind of log source?

**A:** `Host sources`

**Q:** What does a SIEM apply to the collected logs to decide what needs a person's attention?

**A:** `detection rules`

**Q:** What do we call a stored record of one or more events?

**A:** `logs`

---

## Task 3 - From Events to Alerts

**Q:** Before any detection rule matches it, what do we call the single generator controller access at 08:05?

**A:** `Event`

**Q:** Which context showed that the generator alert was expected?

**A:** `maintenance schedule`

The maintenance schedule listed a "Daily generator status check at 08:05", which matches the alert.

**Q:** Does an alert alone confirm that an incident has happened?

**A:** `No`

To close the alert, I chose **Expected activity** ("Close it with the schedule as evidence").

![Alert queue: maintenance schedule and "Expected activity" selected](screenshots/2-alert-expected-activity.png)

---

## Task 4 - Investigating the Blackout

The alert was "Grid controller heartbeat lost" on asset `GRID-TRAIN-01`, raised at 08:15.

**Q:** Which destination was not approved for GRID-TRAIN-01?

**A:** `10.10.24.19`

**Q:** What happened immediately after the repeated connections?

**A:** The controller heartbeat stopped.

**Q:** What should McSkidy do with the alert?

**A:** Escalate for investigation.

I pinned the two events that mattered:

1. **08:13:** `GRID-TRAIN-01` connected to `10.10.24.19`, an IP address that is not on the approved list, three times.
2. **08:14:** The controller's heartbeat stopped one minute after the three connections, which also needed attention.

I did not pin the other two events, because they are explained by the known context:

1. **08:11:** The update went to `updates.wareville.local`, which is an approved destination.
2. **08:12:** The sign-in from `TBFC-LAPTOP-07` used a test account, which admins use for checks.

![Event timeline with the two key events pinned and "Escalate for investigation" selected](screenshots/3-blackout-evidence-pinned.png)

---

## Task 5 - From Lead to Hand-off

**Q:** At this point, is the grid activity a confirmed incident, or still a lead to investigate?

**A:** `Lead to investigate`

**Q:** Should the hand-off name who caused the activity?

**A:** `No`

**Q:** Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen?

I built the analyst hand-off from the evidence I gathered:

| Field | Selection |
|---|---|
| Affected asset | `GRID-TRAIN-01` |
| Useful observation | It contacted an unapproved destination three times before its heartbeat stopped |
| Next action | Escalate for further investigation |

![Analyst hand-off form for Case W-1315](screenshots/4-analyst-handoff.png)

Submitting the hand-off revealed the flag on the case-closed screen.

![Case closed screen with the flag masked](screenshots/5-case-closed-flag.png)
