# Day 12: Last Cookie Standing

**Room:** https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p

## Objectives

- Explain how race conditions occur when concurrent requests access and modify the same backend state.
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.

---

## Task 1 - Introduction

I started both machines: the attacker machine (AttackBox) and the lab machine.

![Virtual environment set up with the AttackBox and lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - Race Conditions

**Q:** What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time?

**A:** `R*** ********n`

**Q:** What makes a race condition possible when several requests reach the same resource before the backend updates its state?

**A:** `t*****`

**Q:** How many investigation tokens should one report generate?

**A:** `O**`

**Q:** What HTTP method is used to issue the token?

**A:** `P***`

**Q:** Is the AI classifier the root cause of this vulnerability (yea/nay)?

**A:** `n**`

The AI Incident Reviewer is assist-only. It only classifies risk and recommends an action. The backend is responsible for enforcing the one-token rule.

**Q:** What flag is revealed after you generate multiple investigation tokens for the same report?

**1. Before the attack.** The Incident Review Portal's **Token Control** section showed "Token issued: No". The security rule says one report should only generate one investigation token, and the Token History was empty (0 tokens).

![Token Control before the attack: no tokens issued](screenshots/2-token-control-before.png)

**2. Sending concurrent requests.** I used the script given in the task. It sends 10 `POST` requests at the same time to the `issue-token` endpoint for report 12.

```python
import concurrent.futures
import requests

URL = "http://<target-ip>/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)
```

```bash
python3 test.py
```

The terminal showed ten "Investigation token issued" responses with ten different tokens, all for the same report. The backend should have issued only one.

![Terminal output with 10 tokens issued](screenshots/3-concurrent-requests-script.png)

**3. Confirming in the portal.** After refreshing the website, **Token Control** showed "Duplicate tokens detected", "Security rule violated" and "Race condition detected: this report generated multiple tokens."

![Token Control showing the race condition detected](screenshots/4-race-condition-detected.png)

**4. The flag.** The **Investigation Complete** section ("race condition confirmed") revealed the flag. The **Token History** listed 10 tokens for report 12, all issued at 18:47:50, which shows that the requests were handled at the same moment.

![Investigation Complete with the flag masked, and the Token History with 10 duplicate tokens](screenshots/5-token-history-flag.png)
