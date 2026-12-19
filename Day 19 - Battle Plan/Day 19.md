# Day 19: Battle Plan

**Room:** https://tryhackme.com/room/offensivefundamentals-aoc2026-b9j7b9y7dh

## Objectives

- Identify the goal, scope and stop condition in an assessment brief.
- Build an attack path from evidence instead of guesses.
- Use the smallest reversible action needed to prove risk, then restore and stop.

---

## Task 1 - The Signed Brief

The signed brief sets out who owns the system, who is testing it, the goal, what is in and out of scope, what is permitted and when to stop.

![The signed assessment brief](screenshots/1-signed-brief.png)

**Q:** Which system is in scope for this assessment?

**A:** `G***-*****-*1`

It is listed under the **In scope** field of the brief.

**Q:** Which part of the assessment brief tells the tester when to stop?

**A:** `s*** ********n`

**Q:** Halfway through the test, Echo spots a likely way into `WAREVILLE-GRID-PROD`. Does the brief permit testing it? (yes/no)

**A:** `N*`

`WAREVILLE-GRID-PROD` is listed under **Out of scope** in the brief (see the screenshot above).

---

## Task 2 - The Attacker's Method

**Q:** Which step of the method turns the brief into one precise question?

**A:** `D***** *** ***l`

**Q:** What should decide the tester's next question?

**A:** `E******e`


**A:** `G***** **********n`

---

## Task 3 - Build the Attack Path

**Q:** What do we call gathering information before active testing?

**A:** `r************e`

**Q:** Which approved account reaches the training controller?

**A:** `t***-****-*******r`

**Q:** Which destination receives the three harmless test signals?

**A:** `1*.**.**.*9`

---

## Task 4 - Prove the Risk, Then Stop

**Q:** What was paused to prove the risk?

**A:** `h*******t`

**Q:** What must the tester do immediately after the interruption is recorded?

**A:** `r*****e`

**Q:** Once the heartbeat is restored and the proof is recorded, the test must end. In The Signed Brief in Task 1, what two-word term names the rule that tells you when to stop testing?

**A:** `s*** ********n`

---

## Task 5 - Report What the Evidence Shows

**Q:** Which part of a finding records what was directly observed?

**A:** `E******e`

**Q:** Which part of a finding records what the assessment did not test or prove?

**A:** `L***t`

**Q:** Under which scope label does Techo's production-grid card appear?

**A:** `O** ** ****e`

**Q:** Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen?

After answering all the questions on the Operation Board, the final screen ("You thought like a tester") revealed the flag.

![Operation Board closed with the flag masked](screenshots/2-operation-closed-flag.png)

---

## Test Timeline (from the Evidence Board)

| Time | Step |
|---|---|
| (brief) | Permission first: target confirmed, `GRID-TRAIN-01` is named in scope |
| (recon) | Found the grid-operator sign-in page; the approved test account was supplied in the brief; the portal connects through `GRID-TRAIN-01` |
| 08:12 | Signed in as `test-grid-operator` from `TBFC-LAPTOP-07` |
| 08:13 | `GRID-TRAIN-01` to `10.10.24.19` was allowed, repeated 3 times |
| 08:14 | Proof: heartbeat interruption recorded |
| After | Heartbeat restored within the limit and proof recorded, so the test stopped |
