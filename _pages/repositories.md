---
layout: page
permalink: /portfolio/
title: portfolio
description:
nav: true
nav_order: 3
---

## Vulnerabilities

### GDCM Out-of-Bounds Write ([CVE-2025-11266](https://www.cve.org/CVERecord?id=CVE-2025-11266))

- [CISA Advisory](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-25-345-01)
- Out-of-bounds write vulnerability I discovered within the [Grassroots DICOM (GDCM)](https://sourceforge.net/projects/gdcm/) library.
- Responsibly disclosed alongside CISA.
- Assigned [CVE-2025-11266](https://www.cve.org/CVERecord?id=CVE-2025-11266).

---

## Custom Exploits

### [Dirty Pipe (CVE-2022-0847)](https://github.com/morgenm/dirtypipe)

- Wrote a Rust-based PoC for the Dirty Pipe vulnerability.
- Arbitrary file overwrite.
- Supports overwriting SUID binaries to escalate privileges.
- Writeup on my [blog](/blog/2025/dirtypipe/).

### [sudo chroot PrivEsc PoC (CVE-2025-32463)](https://github.com/morgenm/sudo-chroot-CVE-2025-32463)

- Rust implementation of CVE-2025-32463.
- Spawns a root shell to escalate privileges.
- Custom payloads are supported.
- Code is on [GitHub](https://github.com/morgenm/sudo-chroot-CVE-2025-32463).

---

## Tools and Utilities

### [BasicGoPot](https://github.com/morgenm/basicgopot)

I wrote BasicGoPot in Go as an HTTP honeypot for collecting malicious file uploads.

- Imitates a file upload site. Saves and logs all files that are uploaded.
- Supports customization of the site using HTML and CSS.
- Uploads files to VirusTotal by default.
- Supports custom WebHooks called on file uploads.
- Can be run with Docker and Docker Compose.
- Writeup covering customization on my [blog](/blog/2023/basicgopot-hybrid-analysis/).

### [GoSec](https://github.com/securego/gosec/)

- Developed slice bound checking ([PR](https://github.com/securego/gosec/pull/973)).
- Improved hardcoded secret scanning ([PR](https://github.com/securego/gosec/pull/971)).

### [NLP AI Phishing Detection](https://github.com/morgenm/nlp-ai-phishing)

- Python code for detecting phishing emails based on email body text.
- Binary classification of emails.
- I achieved 98.6% accuracy on the validation data taken from the publicly available corpora. For fun, I applied it to my own email inbox, which achieved 91.4% accuracy.
- Writeup of methods and findings on my [blog](/blog/2023/phishing-detection-ai/).

### [MLWL](https://github.com/morgenm/mlwl) (Machine Learning Wordlist Generation)

- Utilizes ML/NLP to generate wordlists for password cracking.
- Word2Vec used to generate a list of similar words/phrases based on an input wordlist.
- Easily generates large targeted wordlists based on user-defined keywords.

### [AutoWebscan](https://github.com/morgenm/auto_webscan)

- Alternative to AutoRecon that scans web services with HTTP proxies support.
- HTTP proxy support allows Burp/ZAP usage when performing discovery scans.
- Additionally allows automated scanning wherever proxies are required.

---

## Reverse Engineering and CTFs

### [Defcon 32 Badge Hacks](https://github.com/morgenm/defcon32_badge_hacks)

- Custom firmware modifications for the Defcon 32 badge.
- Added functionality for running Rubber Ducky scripts over USB connection.

### [Malwarebytes 2017 Crackme](/blog/tag/malwarebytes-crackme/)

- Reverse engineered Malwarebytes 2017 Crackme challenge.
- Writeups of my process and findings on my blog.

### [Defcon 32 BioHacking Village CTF](https://defcon.org/html/defcon-32/dc-32-contest-results.html)

- Our team, Ostrich Lab, achieved 2nd place out of 66 teams.
- We scored 10,290 out of 13,182 possible points.
