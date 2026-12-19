# Web Reconnaissance — Notes & Cheat-Sheet

Personal study notes, command cheat-sheets, and methodology write-ups from my
hands-on web reconnaissance practice (HTB Academy, TryHackMe, and lab exercises).

I'm learning offensive security with a focus on **penetration testing** and
building toward the **HTB CPTS** certification. This repo is where I document
what I learn so I can review it, improve it, and share it.

> **Still learning — notes may contain mistakes. Corrections and suggestions are welcome.**

## Contents

| Path | What's inside |
|------|---------------|
| [`cheatsheet/web-recon-commands.md`](cheatsheet/web-recon-commands.md) | Command reference for every web-recon phase (WHOIS, DNS, subdomains, vhosts, fingerprinting, crawling, dorking, archives, automation) |
| [`writeups/htb-information-gathering-web.md`](writeups/htb-information-gathering-web.md) | Methodology write-up of the HTB *Information Gathering – Web Edition* module (approach & lessons — **no answers/flags**) |

## Topics covered

- WHOIS & DNS enumeration (incl. zone transfers)
- Subdomain and virtual-host brute-forcing (`ffuf`, `gobuster`)
- Web server / CMS / WAF fingerprinting (`curl`, `whatweb`, `wafw00f`, `nikto`)
- `robots.txt`, `.well-known`, `sitemap.xml` analysis
- Web crawling (ReconSpider / Scrapy)
- Search-engine discovery (Google Dorking) & the Wayback Machine
- Recon automation (FinalRecon)

## Tooling

`Kali Linux` · `ffuf` · `gobuster` · `nmap` · `whatweb` · `wafw00f` · `nikto` ·
`dig` · `whois` · `curl` · `jq` · `Scrapy` · `FinalRecon`

## ⚖️ Legal & ethical disclaimer

All techniques documented here are for **educational purposes** and were
practiced **only** against systems I am explicitly authorised to test:
Hack The Box / TryHackMe lab machines, my own virtual machines, and in-scope
bug-bounty targets. **Never** run these techniques against systems you do not
own or have **written permission** to test. Unauthorised scanning or access is
illegal. The author takes no responsibility for misuse.

No flags, answer keys, credentials, API keys, or client-confidential data are
published in this repository.

## License

Released under the [MIT License](LICENSE).
