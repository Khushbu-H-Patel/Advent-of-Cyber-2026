# Day 1: Who's Home?

**Room:** https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91

## Objectives

- Understand what an operating system does and why it keeps track of user accounts.
- Tell the difference between standard user and administrator accounts, and explain how groups and built-in accounts fit in.
- Use Local Users and Groups and Event Viewer to review accounts, account creations and logins.
- Spot a suspicious account and disable it.

---

## Task 4 - Setting the Scene

**Q:** What tells hardware what to do?

**A:** `o******* ****m` (found in the explanation given in the task itself)

## Task 5 - Keys to the Workshop

**Q:** Which group gives an account full control of a Windows machine?

**A:** `A*************` (found in the explanation given in the task itself)

**Q:** Which tool shows a record of events on a Windows machine?

**A:** `E**** ****r` (found in the explanation given in the task itself)

**Q:** What Event ID shows a successful login?

**A:** `4***` (found in the explanation given in the task itself)

---

## Task 6 - The Uninvited Guest

I opened the site by clicking the **View Site** button in Task 6 and followed the steps given in the task.

**Q:** Who is the Employee of the Month?

**A:** When I opened the mail, the announcement email gave the answer to this question.

![Employee of the Month email](screenshots/1-employee-of-the-month-mail.png)

**Q:** Who is the new intern?

**A:** When I opened the notice board, one of the notes gave the answer to this question.

![Notice board](screenshots/2-notice-board.png)

**Q:** What is the flag you receive after disabling the imposter's account?

**A:** Investigating the logins

I opened **Event Viewer**, went to **Windows Logs --> Security**, and filtered for Event ID `4624` (successful logon). There were three events on 1 Dec 2026:

| Time (1 Dec 2026) | Account | Verdict |
|---|---|---|
| 02:00 | `svc_back` | Legitimate. The notice board says "Backups run every night at 2am". |
| 08:00 | McSkidy | Legitimate. This was McSkidy's own login. |
| 03:12 | `betti_user` | **Suspicious.** Logon Type 10 (Remote) at an odd hour, not matching any known activity. |

![Event Viewer filtered on Event ID 4624](screenshots/3-event-viewer-4624.png)

**Disabling the account**

I opened **Local Users and Groups** from the desktop, found the `betti_user` account, and ticked **Account is disabled**. Completing this revealed the flag.

![Disabling the betti_user account](screenshots/4-disable-betti-user.png)
