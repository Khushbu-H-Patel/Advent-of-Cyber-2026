# Day 7: Home (Page) Alone

**Room:** https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an

## Objectives

- Learn the building blocks of a web page: HTML, CSS and JS.
- Explore how the World Wide Web works behind the scenes.
- Investigate the URL and get closer to uncovering the AoC mystery.

---

## Task 2 - How a Web Page is Made

I clicked **View Site** in Task 2. The demo site has three tabs:

1. **The Site** ("What the victim sees"): the page that email recipients saw when they clicked the link.
2. **The Code** ("What the developer sees"): the code your browser reads and builds the page from.
3. **The Request** ("What the analyst sees"): the DNS lookup, plus the HTTP request and response.

![The Site tab: the fake TBFC Holiday Gift Portal](screenshots/1-the-site.png)

**Q:** What language defines the structure of web pages and uses tags like `<p>`?

**A:** `HTML` [Found from the task explanation itself]

**Q:** In the demo site (View Site → The Code - What the developer sees), what is the hex value of the page's background (e.g., `#AB2CD5`)?

**A:** `#fdf6e3` 

I followed the path given in the question, opened the **The Code** tab and checked the `background` property under `body` in the `<style>` block.

![The Code tab with the style block highlighted](screenshots/2-the-code-background.png)

**Q:** What language can be used for web page animation and interactivity?

**A:** `JavaScript` [Found from the task explanation itself]

---

## Task 3 - GET Bandits and Their Site

**Q:** What is the IP address of the malicious `tbfc-holiday-2026.thm` domain?

**A:** `10.10.87.42`

Found in the **DNS LOOKUP** block of the third tab, **The Request**. The DNS resolver replies to the browser with the server's IP address.

![DNS lookup showing the server IP address](screenshots/3-dns-lookup-ip.png)

**Q:** What User-Agent header did the browser provide?

**A:** `Mozilla/5.0`

Found in the **REQUEST** block of **The Request** tab.

![Request block with the User-Agent header highlighted](screenshots/4-request-user-agent.png)

**Q:** What status code did the web server return?

**A:** `200`

Found in the **RESPONSE** block of **The Request** tab (`HTTP/1.1 200 OK`).

![Response block with the status code highlighted](screenshots/5-response-status-code.png)
