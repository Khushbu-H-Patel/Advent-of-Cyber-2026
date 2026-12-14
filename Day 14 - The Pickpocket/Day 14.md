# Day 14: The Pickpocket

**Room:** https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31

## Objectives

- Understand what malware is, and the myths that let it succeed.
- Recognise the main types of malware and how they differ.
- See how an **info stealer** lifts the passwords saved in your web browser.
- Learn the everyday habits that stop it: a password manager, MFA and careful downloads.
- Watch a safe stand-in info stealer at work, and see a password manager shut it down.

---

## Task 1 - Introduction

I started the lab machine given in the task.

![Virtual environment set up with the lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - What is Malware?

**Q:** What two words is "malware" short for?

**A:** `m******** *******e`

**Q:** Which type of malware pretends to be something safe so that you'll open it?

**A:** `T****n`

**Q:** Which type of malware quietly watches and steals your data? (One word)

**A:** `S*****e`

---

## Task 3 - There's No Such Thing as Free Software

**Q:** According to this task, what should you use instead of your browser to store your passwords? (Two words)

**A:** `p******* ******r`

**Q:** What is the name of the security habit, often called "two-step verification," that requires a second thing besides your password to log in?

**A:** `M****-***** *************n` (`MFA`)

**Q:** The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same [ ? ] as the passwords. (One word)

**A:** `C******r`

**Q:** Is a cracked copy of expensive software a safe way to save money? (Yea/Nay)

**A:** `n*y`

---

## Task 4 - Catch It in the Act

### Stealing the browser passwords

**Q:** What is the flag hidden among the stolen logins?

On the lab machine I went into the `recovered-tool` folder, which holds the safe stand-in info stealer, and ran the script:

```bash
cd recovered-tool/
ls
./peek-passwords.sh
```

Within a couple of seconds, the tool printed every login saved in the browser (4 sites, each with a username and password) in plain text. One of the passwords was the flag.

![peek-passwords.sh listing the saved logins, with the flag masked](screenshots/2-peek-passwords-flag.png)

### Trying the password manager vault

**Q:** When you pointed the tool at the password manager vault, what did it manage to steal? (One word)

**A:** `N*****g`

```bash
./peek-passwords.sh --target vault
```

The tool reported that the vault (`vanfreezy.kdbx`) is **locked**. It needs a master password that is not stored on the machine, so nothing was stolen. The master password is known only to the user, and not to the machine or the browser.

![Tool reporting the vault is locked and nothing was stolen](screenshots/3-vault-nothing-stolen.png)
