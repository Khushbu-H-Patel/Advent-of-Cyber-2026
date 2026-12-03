# Advent of Cyber 2026 - Day 3: Gone Phishing

**Room:** https://tryhackme.com/room/phishing-aoc2026-o2380uhfet

## Objectives

- Understand why phishing works.
- Identify the red flags that indicate a phishing email.

---

## Task 2 - Why Phishing Works

**Q:** Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it?

**A:** `s***** **********g`

**Q:** The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create?

**A:** `u******`

**Q:** The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines?

**A:** `p*****`

## Task 3 - Reading the Red Flags

**Q:** On a desktop, what action lets you preview a link's true destination without clicking it?

**A:** `h***`

**Q:** An email's display name reads TBFC HR, but the real address ends in `@wareviIle.thm` with a capital I (`I`) where the lowercase l (`l`) should be. What kind of deceptive domain is this?

**A:** `l******** *****n`

**Q:** You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called?

**A:** `s***** *****l`

---

## Task 4 - The Verdict

**Q:** What is the flag the Wareville inbox reveals once you clear the pass threshold?

I reviewed all 11 emails in the Wareville inbox and classified each one as legitimate or phishing.

### Email 1 - Legitimate

- **Sender address:** `security@wareville.thm` is consistent with the organization's internal domain.
- **No suspicious links:** The email contains no links or attachments.
- **No sensitive information requested:** It does not ask for credentials, personal information or payment.
- **No urgency or pressure:** It does not threaten account suspension or demand immediate action.
- **Appropriate content:** It gives standard cybersecurity awareness guidance about holiday phishing scams.

![Email 1](screenshots/1-email-01-security-reminder.png)

### Email 2 - Phishing

- The "Re:" subject and the casual "Hi again" imply a conversation that never actually happened.
- `wareville-finance-team.net` only looks like `wareville.thm` if you don't check closely. It is a different domain entirely.
- Approving an invoice through a link in an email, instead of your usual finance system, is exactly how these scams get paid.

![Email 2](screenshots/2-email-02-invoice-follow-up.png)

### Email 3 - Phishing

- **Suspicious sender address:** `billing@cloud-tbfc-renew.info` does not match the expected `wareville.thm` domain.
- **Suspicious URL:** `https://cloud-tbfc-renew.info/pay?ref=8821` leads to an unverified external domain.
- **Artificial urgency:** Requires subscription renewal within a few hours.
- **Fear tactics:** Threatens account suspension and permanent loss of files.
- **Enticing offer:** An unusually generous 80% discount encourages immediate action.
- **Inconsistent reasoning:** Unusual account activity should trigger a security investigation, not a subscription renewal offer.
- **Generic greeting:** Uses "Hello" instead of the recipient's name.

![Email 3](screenshots/3-email-03-cloud-billing.png)

### Email 4 - Phishing

- **Suspicious sender address:** `promo@fanbundle-rewards.info` does not match the legitimate `wareville.thm` domain.
- **Suspicious URL:** `https://fanbundle-rewards.info/redeem?code=WC2026` leads to an unverified external website.
- **Generic greeting:** "Dear Valued Employee" rather than a personalized greeting.
- **Artificial urgency:** The offer closes tonight.
- **Scarcity tactics:** Limited availability encourages recipients to act without verifying.
- **Reward-based bait:** A free World Cup fan bundle is used to attract recipients.

![Email 4](screenshots/4-email-04-fan-bundle.png)

### Email 5 - Phishing

- **Sender impersonation:** The display name says "Google AI Talent Team", but the actual sender is `noreply-events@zoom-webinars.us`.
- **Suspicious domain:** `zoom-webinars.us` is neither the official Zoom domain (`zoom.us`) nor Google's (`google.com`).
- **Suspicious URL:** `https://zoom-webinars.us/apply?ref=gai` leads to a potentially fraudulent website.
- **Generic greeting:** Uses "Hi there" without identifying the candidate.
- **Artificial urgency:** Claims interview slots are limited to encourage immediate action.
- **Unsolicited job offer:** Gives no specific information about the candidate's qualifications, the recruiter or the job requirements.

![Email 5](screenshots/5-email-05-google-ai-talent.png)

### Email 6 - Phishing

- **Suspicious sender address:** `claims@perks-giveaway-now.thm` does not match the legitimate `wareville.thm` domain.
- **Domain mismatch:** The sender uses `perks-giveaway-now.thm`, while the embedded link uses `perks-giveaway-now.com`.
- **Suspicious URL:** `https://perks-giveaway-now.com/claim?ref=99213` leads to an unverified external website.
- **Artificial urgency:** "Final Reminder" and a midnight deadline pressure recipients.
- **Scarcity tactics:** Claims the offer will not reopen once stock runs out.
- **Reward-based bait:** A free dash cam encourages recipients to click.
- **Generic greeting:** Uses "Hello" without personalization.

![Email 6](screenshots/6-email-06-dash-cam.png)

### Email 7 - Legitimate

- **Valid sender domain:** `facilities@wareville.thm` matches the organization's internal domain.
- **Legitimate-looking URL:** `https://wareville.thm/facilities/deliveries` uses the same domain as the sender.
- **Personalized greeting:** Addresses the recipient as McSkidy.
- **No artificial urgency:** Does not pressure the recipient to act immediately.
- **No sensitive information requested:** Does not ask for credentials, payment or personal information.
- **Reasonable business context:** An office supplies delivery confirmation fits the Facilities department's responsibilities.

![Email 7](screenshots/7-email-07-facilities-delivery.png)

### Email 8 - Legitimate

- **Valid sender address:** `it-support@wareville.thm` matches the organization's internal domain.
- **Legitimate-looking URL:** `https://wareville.thm/account/password` uses the correct organizational domain.
- **Personalized greeting:** Addresses the recipient as McSkidy.
- **Reasonable deadline:** Gives three days to update the password rather than demanding immediate action.
- **Appropriate business context:** Refers to the organization's standard password rotation policy.
- **No excessive pressure:** Lets recipients ignore the notice if they have already updated their password.

![Email 8](screenshots/8-email-08-password-expiry.png)

### Email 9 - Phishing

- **Suspicious sender address:** `security-noreply@wareville-secure-alerts.net` does not match the legitimate `wareville.thm` domain.
- **Lookalike domain:** `wareville-secure-alerts.net` impersonates the organization's IT Security department.
- **Suspicious URL:** `https://wareville-secure-alerts.net/review?acct=mcskidy` leads to an unverified external website.
- **Fear-based tactics:** Claims an unauthorized sign-in may have occurred.
- **Sense of urgency:** Pushes the recipient to secure their account immediately.
- **Generic greeting:** Uses "Hi" without the recipient's name.
- **Vague sign-in details:** Both the location and device are listed as unknown.

![Email 9](screenshots/9-email-09-unusual-signin.png)

### Email 10 - Phishing

- **Deceptive URL:** `https://wareville.thm-file-restore.net/confirm?id=88213` is not part of the legitimate `wareville.thm` domain.
- **Domain impersonation:** The actual registered domain is `thm-file-restore.net`. The attacker uses `wareville` as a subdomain to make it look legitimate.
- **Potential sender spoofing:** Although `alerts@wareville.thm` looks legitimate, sender addresses can be spoofed.
- **Artificial urgency:** Threatens permanent file deletion within 24 hours.
- **Fear-based manipulation:** Claims 1,204 photos and 86 videos are at risk of permanent deletion.
- **Generic greeting:** Uses "Dear Customer" instead of the employee's name.
- **Suspicious business logic:** Temporarily blocking an account for security reasons should not normally lead to permanent file deletion.

![Email 10](screenshots/10-email-10-account-blocked.png)

### Email 11 - Phishing

- **Lookalike sender domain:** `townhall@warevile.thm` is misspelled. The legitimate domain is `wareville.thm` (with two consecutive Ls). This is an example of **typosquatting**.
- **Suspicious URL:** `https://tbfc-holiday-2026.thm/confirm` does not match the legitimate domain.
- **Too-good-to-be-true offer:** An entire month of fully paid leave plus an end-of-year gift.
- **Artificial urgency:** Requires confirmation before Friday.
- **Emotional manipulation:** Exploits employees' excitement about holiday benefits and rewards.
- **Inconsistent timing:** The email is dated December 15 but offers the entire month of December off.
- **Authority impersonation:** Claims to represent the Human Resources team to build trust.

![Email 11](screenshots/11-email-11-fully-paid-december.png)

### Result

Classifying all the emails correctly cleared the pass threshold and revealed the flag.

![Flag screen](screenshots/12-flag-you-held-the-line.png)
