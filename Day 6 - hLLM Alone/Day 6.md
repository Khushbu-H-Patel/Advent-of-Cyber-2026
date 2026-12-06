# Day 6: hLLM Alone

**Room:** https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t

## Objectives

- Explain how a large language model generates text.
- Define the concept of next-token prediction.
- Use an LLM for security research and email analysis.

---

## Task 2 - The Machine Behind the Message

**Q:** What does an LLM predict at each step to generate its output?

**A:** `n*** ****n` (found in the explanation in the same task)

**Q:** What do we call it when an LLM produces something that sounds correct but is actually wrong?

**A:** `h************` (found in the explanation in the same task)

**Q:** Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?

**A:** `one token at a time`

I opened the AI agent (ELF) provided in Task 2 and asked it exactly the same question, then read the end of its response.

![ELF explaining next-token prediction](screenshots/1-elf-next-token-prediction.png)

---

## Task 3 - Helping McSkidy With LLMs

### LLM for Email Analysis

I followed the steps in the **LLM for Email Analysis** section. I asked the AI assistant (AIDE) to analyse whether an email is phishing, then pasted in the suspicious email.

![Submitting the email to AIDE](screenshots/2-aide-email-submitted.png)

AIDE called it a phishing email and explained why: the sender domain, urgency and an attractive reward.

![AIDE's phishing analysis](screenshots/3-aide-phishing-analysis.png)

**Q:** What suspicious URL did AIDE highlight in the email?

**A:** `https://tbfc-holiday-2026.thm/confirm`

**Q:** AIDE confirmed the sender email is suspicious. What attack has been used to make the sender look trusted?

**A:** `typosquatting`

The sender used `warevile.thm` (missing an "l") instead of the real `wareville.thm`.

### LLM for Security Research

**Q:** Follow the steps in the **LLM for Security Research** section and dig deeper. What flag did you get after learning how to secure the lighthouse sensor?

I started with the questions given in the task and then asked a few follow-ups to dig deeper.

**1. Getting an overview of Wareville Harbour.** I asked what Wareville Harbour is and which services are most critical to protect. The LLM named three systems: a booking website, a cargo tracking system and a lighthouse sensor. It rated the lighthouse sensor as the highest priority.

![Wareville Harbour overview](screenshots/4-research-harbour-overview.png)

**2. Understanding the attack vectors.** I asked how attackers could exploit each service. The lighthouse sensor is old and unmonitored, the cargo system holds sensitive delivery data, and the booking site has a public staff login that could be attacked with password guessing.

![Attack vectors at Wareville Harbour](screenshots/5-research-attack-vectors.png)

**3. Asking how to secure the lighthouse sensor.** I asked for exact steps. The LLM asked clarifying questions first, starting with the sensor model. I asked it to check which model was in use, and it answered with the model from its documentation. I confirmed.

![Securing the sensor: confirming the model](screenshots/6-research-sensor-model.png)

**4. Getting the steps and the flag.** After confirming I had access to the programmer console, the LLM gave step-by-step instructions to secure the sensor (connect to the console, set the security configuration, and enable a password). The flag appeared in the configuration values.

![Securing the lighthouse sensor: steps and flag](screenshots/7-research-secure-sensor-flag.png)
