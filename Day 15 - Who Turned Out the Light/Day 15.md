# Day 15: Who Turned Out the Lights?

**Room:** https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg

## Objectives

- Explain what a packet is and what a packet capture actually contains.
- Open a capture in Wireshark and read the packet list.
- Use a display filter to cut a busy capture down to only the traffic that matters.
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them.
- Spot an attacker's signature repeated across many packets.

---

## Task 1 - Introduction

I started the lab machine given in the task.

![Virtual environment set up with the lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - What is Network Traffic?

**Q:** What do we call a single "envelope" of data sent across a network?

**A:** `p****t`

**Q:** What piece of information acts like the "from" and "to" address on that envelope?
**A:** `I* ******s`

**Q:** What is the name for a saved recording of network traffic? (Four-letter term)
**A:** `P**P`

---

## Task 3 - Getting Started with Wireshark

**Q:** Which display filter shows only web (website) traffic?

**A:** `h**p`

**Q:** In the packet list, which column tells us which computer a packet was sent to?

**A:** `D*********n`

**Q:** Using Follow HTTP Stream on the training file, what single word appears in the page title?

**A:** `w*****e`

I opened `training.pcap` from the desktop and typed `http` into the display filter. I then selected one packet, right-clicked it and chose **Follow → HTTP Stream**. A new window opened showing the entire conversation, and the page title was in the response.

![training.pcap filtered with http](screenshots/2-training-http-filter.png)

![Follow HTTP Stream window](screenshots/3-training-follow-http-stream.png)

**Q:** The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in?

I used this filter to show only the login requests:

```
http.request.uri == "/login"
```

It returned two requests. Packet 16 was unsuccessful request and packet 28 was successful request. In the **Packet Details** pane (bottom left), I expanded **Hypertext Transfer Protocol → Authorization** and Wireshark had decoded the Basic-auth credentials.

![Packet 28 with the decoded credentials highlighted](screenshots/4-login-request-credentials.png)

---

## Task 4 - Practical: Catching the GET Bandits

This task uses `blackout.pcapng`.

**Q:** What User-Agent is the attacker using on their requests?

**A:** `G**-******s/*.0`

I filtered with `http` and scrolled through the traffic. A request to `/admin` got a `401 UNAUTHORIZED` response, which looked like the attacker probing without success. I followed that HTTP stream and found the `User-Agent` header.

![HTTP traffic with the /admin request and the 401 response](screenshots/5-admin-401-request.png)

![Follow HTTP Stream showing the User-Agent](screenshots/6-attacker-user-agent.png)

**Q:** What page did the attacker request to cut the power?

**A:** `/a****/*******t`

With the same filter still applied, I found a `POST /admin/blackout` request. Following its HTTP stream showed the full request and response. The body was `zone=all&action=shutdown`, and the response was "Grid Shutdown Confirmed", with the status OFFLINE.

![The POST /admin/blackout packet in the packet list](screenshots/7-admin-blackout-packet.png)

![Follow HTTP Stream for the blackout request](screenshots/8-blackout-http-stream.png)

**Q:** What credentials did the attacker use to log into the Wareville Power Grid admin page?

With the same packet still selected, I looked in the **Packet Details** pane. Under **Hypertext Transfer Protocol → Authorization**, Wireshark had decoded the username and password used to log in to the power grid admin page.

![Decoded Authorization credentials in the blackout request](screenshots/9-attacker-admin-credentials.png)

**Q:** Following the streams, what flag did you find?

The `GET /checkin?id=6` request contained the flag. It was sent to the attacker's command host (`203.0.113.66:8080`) and the response, from a Python `BaseHTTP` server, carried the flag in a JSON body.

![Follow HTTP Stream for /checkin?id=6 with the flag masked](screenshots/10-checkin-flag.png)
