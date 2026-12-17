### Hi, I'm Ovneet

First-year student, learning offensive security.

Most of my evenings right now go into TryHackMe and Hack The Box. The pattern so far: enumerate everything, get stuck on privilege escalation, read the writeup, then go back and figure out what I should have noticed.

**Working on**

- Linux, properly. Permissions, processes, cron, SUID, all the things privesc loves
- Web attacks by doing them: SQLi, XSS, IDOR, broken auth
- Networking basics: nmap, what's actually running on those ports, reading traffic in Wireshark
- Keeping notes on every box I do, so I stop solving the same problem twice

**Something I built**

[CampusSwap](https://github.com/kournaina76-eng/campusswap) is a marketplace for students at my college to sell or swap textbooks, notes, calculators and lab gear. Node.js, Express, SQLite, plain HTML and JS.

It's the first thing that made security feel real to me, because suddenly it was my login page and my database. Some of what went into it:

- Sign-in uses 6-digit email codes that are hashed before they're stored, expire after 10 minutes, and stop working after 5 wrong guesses
- Session tokens are stored hashed too, in an HttpOnly cookie
- Uploaded photos are checked by their actual file bytes, not by the extension
- Login, uploads, messages and reports are rate limited
- Chats can only be read by the two people in them

Next step is attacking it the way I'd attack a box. If you find a bug before I do, please open an issue. I'd really like to know.

**Tools I'm getting comfortable with**

nmap, Burp Suite, gobuster, Wireshark, netcat, Python, Bash, JavaScript

**Elsewhere**

TryHackMe · Hack The Box

<!--
  To link your profiles, replace the "Elsewhere" line above with:
  [TryHackMe](https://tryhackme.com/p/YOUR_THM_USERNAME) · [Hack The Box](https://app.hackthebox.com/profile/YOUR_HTB_ID)
-->
