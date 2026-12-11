# Day 10: Let Myself In

**Room:** https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp

## Objectives

- Understand what an authentication bypass is and why login pages are prime targets.
- Understand what SQL injection is and why it's dangerous.
- Bypass a login using a basic SQL injection payload.
- Understand how parameterised queries prevent SQL injection.

---

## Task 2 - Breaking In

**Q:** What type of vulnerability allows an attacker to manipulate SQL queries through user input?

**A:** `S** ********n` 


**Q:** What is the flag displayed on the admin dashboard after successfully bypassing the login?

The target was the "Bank of Wareville" admin portal. I used a typical SQL injection pattern in the **username** field and left the password field empty:

```
mcskidy' OR 1=1 --
```

The login form builds its SQL query by pasting my input straight into the string, so the query becomes:

```sql
SELECT * FROM users WHERE username = 'mcskidy' OR 1=1 -- ' AND password = '';
```

- `'` closes the username string early.
- `OR 1=1` is always true, so the condition matches.
- `--` starts a comment, so the database ignores the rest of the line, including the password check.

The portal's **Query Preview** shows this live as you type. It makes it clear that nothing stops the input from breaking out of the string.

![Login page with the payload entered and the query preview](screenshots/1-sqli-payload-query-preview.png)

After logging in, the admin dashboard said "Authentication bypassed! You're in, McSkidy." and showed the flag.

![Admin dashboard with the flag masked](screenshots/2-admin-dashboard-flag.png)


**Q:** What type of SQL query defence treats user input as data rather than executable code?

**A:** `P************ ******s`

**Q:** In SQL, what is the name for the `--` sequence that tells the database to ignore the rest of a line?

**A:** `C******`
