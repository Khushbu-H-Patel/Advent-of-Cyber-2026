# Day 17: Unwrap the Evidence

**Room:** https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8

## Objectives

- Understand how a computer really identifies a file, and why a file can appear "broken".
- Repair a corrupted file by hand and open it.
- Read the hidden information a file remembers about itself.
- Uncover and extract data secretly hidden inside a file.

---

## Task 1 - Introduction

I started the lab machine given in Task 1.

![Virtual environment set up with the lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - Bringing the Evidence Back to Life

### What does `file` report?

**Q:** When you first run the `file` command on the evidence (before repairing it), what does the system report the file type as?

**A:** `d**a`

I ran the `file` command to see what type of file `grid_dump` is. It couldn't tell, so it reported only `data`.

```bash
file grid_dump
```

![file reports grid_dump as plain data](screenshots/2-file-command-data.png)

### Repairing the file

**Q:** What type of file is the evidence?

**A:** `J**G`

Because `file` returned only `data`, I used `xxd` to look at the first bytes of the file. The text on the right-hand side showed `JFIF` and `Exif`, so it looked like a JPEG whose **magic bytes** had been tampered with. I looked up the JPEG magic bytes in the table in the same task. They are `FF D8 FF`. I replaced the corrupted bytes at the start of the file with the correct ones using `hexedit`, then ran `file` again. This time it reported a JPEG image, and the file showed up as an image on the desktop instead of a plain file.

```bash
xxd grid_dump | head -4     # first bytes are wrong, but JFIF/Exif is visible
hexedit grid_dump           # replace the first bytes with FF D8 FF
xxd grid_dump | head -4     # confirm: ffd8 ffe0 ...
file grid_dump              # now reports JPEG image data
```

![xxd before and after hexedit, then file reporting a JPEG](screenshots/3-xxd-hexedit-file-fixed.png)

![The file now shows as an image on the desktop](screenshots/4-desktop-image-icon.png)

**Q:** What is the full magic byte signature (in hex) you restored to revive the evidence file?

**A:** `F* ** *F`

### The operation name

**Q:** What did the bandits name this operation?

**A:** `o********-*******t`

When I opened the repaired image, the name was written across the bottom.

![The repaired image showing the operation name](screenshots/5-operation-blackout-image.png)

---

## Task 3 - What the File Remembers

**Q:** What is the original date and time the `grid_dump` photo was taken? (Format: YYYY:MM:DD HH:MM:SS)

**A:** I used `exiftool`, which reads a file's metadata, to find when the photo was taken.

```bash
exiftool -DateTimeOriginal grid_dump
```

![exiftool showing Date/Time Original](screenshots/6-exiftool-datetime.png)

**Q:** Paste the GPS coordinates into a mapping service. Which city do they point to?

**A:** I ran `exiftool` with the `-c` option to get the coordinates as plain decimal numbers:

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

The output was `51.507400 N, 0.127800 W`. Because the longitude is **West**, I added a minus sign to it, so the final latitude and longitude are `51.507400, -0.127800`. I put those into Google Maps, and it pointed to London, United Kingdom.

![exiftool showing the GPS position](screenshots/7-exiftool-gps.png)

![Google Maps showing London, United Kingdom](screenshots/8-google-maps-london.png)

---

## Task 4 - The Bandits' Hidden Stash

**Q:** What password did you find hidden inside the file?

I ran `strings` on the image. A readable note was sitting at the very end of the file, after the image data. It gave the "vault key", which is the password. I also noticed the name `orders.txt` in the output, which hinted that a zip archive was hidden in the file.

```bash
strings grid_dump
```

![strings output with the vault key masked](screenshots/9-strings-vault-key.png)

### Hidden file type

**Q:** According to the `binwalk` output, what type of file is hidden inside the image?

**A:** `zip`

`binwalk` found the JPEG, then an encrypted **Zip archive** at offset `600587` (`0x92A0B`) containing `orders.txt`.

```bash
binwalk grid_dump
```

![binwalk output with the Zip archive highlighted](screenshots/10-binwalk-zip.png)

Since it was a zip archive, I used `unzip` on the image. The archive was encrypted, so it asked for a password, which was the one I found with `strings`. It extracted `orders.txt`, and I read it with `cat`.

```bash
unzip grid_dump
ls
cat orders.txt
```

![unzip, then cat orders.txt showing the C2 server and the instruction](screenshots/11-unzip-orders-txt.png)

**Q:** According to the recovered note, what is the IP address of the GET Bandits' control server?

**A:** `1*.**.**.*7` 

**Q:** According to the note, what must be disabled to restore the power?

**A:** `g*** ******t`


