# Web Recon — Command Cheat-Sheet

Quick reference for the web reconnaissance workflow.
**Authorised targets only** (HTB/THM labs, your own VMs, in-scope bug bounty).

- **PASSIVE** = does not touch the target (not in its logs)
- **ACTIVE** = sends requests to the target (needs authorisation)

---

## 0. Setup

| Command | What it does |
|---|---|
| `sudo pkill openvpn` | Kill a stale VPN tunnel |
| `sudo openvpn academy.ovpn` | Connect the HTB VPN (own Kali) |
| `curl -s -o /dev/null -w "%{http_code}\n" http://IP:PORT/` | Check connectivity (public IP:port often needs no VPN) |
| `sudo sh -c 'echo "IP domain.htb" >> /etc/hosts'` | Map domain -> IP (required for vhosts) |
| `sudo sed -i '/domain.htb/d' /etc/hosts` | Remove an old mapping (when the IP changes) |

## 1. DNS & Zone Transfer (passive)

| Command | What it does |
|---|---|
| `dig domain.htb A / MX / NS / TXT` | Query a specific DNS record type |
| `dig +short domain.htb` | Show only the answer |
| `dig axfr @NAMESERVER domain.htb` | Zone transfer — dumps the whole zone if misconfigured |
| `dnsenum domain.htb` | Automated DNS + subdomain enumeration |

## 2. Subdomain brute-force (passive)

| Command | What it does |
|---|---|
| `ffuf -w WL:FUZZ -u http://IP:PORT/ -H "Host: FUZZ.domain.htb" -fs SIZE -s` | VHost brute. `-fs` filters the empty response, `-s` = clean output |
| `gobuster vhost -u http://domain.htb:PORT -w WL --append-domain` | VHost brute (gobuster). `--append-domain` is required |
| `.../DNS/subdomains-top1million-110000.txt` | Use a **large** wordlist — small ones miss subdomains |

> **Chain:** once you find a subdomain, brute-force **under** it too:
> `-H "Host: FUZZ.web1337.domain.htb"`.

## 3. Virtual Hosts (active)

| Command | What it does |
|---|---|
| `curl -s http://sub.domain.htb:PORT/` | Fetch a vhost (via /etc/hosts mapping) |
| `curl -s -H "Host: sub.domain.htb" http://IP:PORT/` | Send the Host header manually (no mapping) |

## 4. Fingerprinting (active)

| Command | What it does |
|---|---|
| `curl -I http://domain.htb` | Banner grab: `Server:` -> web server + OS |
| `curl -IL http://domain.htb` | Follow the full redirect chain |
| `whatweb http://domain.htb` | Identify technologies / CMS |
| `wafw00f http://domain.htb` | Detect a WAF (do this **before** recon) |
| `nikto -h domain.htb -Tuning b` | Vuln + fingerprint scan (`-Tuning b` = software ID) |
| `nmap -sV -p- -Pn domain.htb` | Port + service/version (`-Pn` = no ping) |

**CMS signatures:** Joomla -> 32-hex cookie + `/administrator/` ·
WordPress -> `wp-login.php`, `wp-json` · Drupal -> `X-Generator: Drupal`.
OS is shown in the `Server:` header parentheses, e.g. `Apache/x (Ubuntu)`.

## 5. robots.txt / .well-known / sitemap (active)

| Command | What it does |
|---|---|
| `curl -s http://domain.htb/robots.txt` | `Disallow:` paths = things the owner hides -> first targets |
| `curl -s http://domain.htb/sitemap.xml` | List of all pages |
| `curl -s http://domain.htb/.well-known/security.txt` | Vulnerability-report contact (RFC 9116) |
| `curl -s http://domain.htb/.well-known/openid-configuration \| jq .` | OAuth/OIDC endpoints, JWKS keys, algorithms |

> `Disallow` means "don't crawl", not "you can't access". In a pentest these
> paths are the most interesting. Sometimes `robots.txt` is a decoy — the real
> data is in the crawl.

## 6. Directory brute-force (active)

| Command | What it does |
|---|---|
| `ffuf -w WL:FUZZ -u http://domain.htb:PORT/FUZZ -ic -s` | Find hidden dirs/files. `-ic` ignores wordlist comments, `-s` = clean. 404s are not matched by default |
| `... -fs SIZE` | Filter a junk response of a given size |
| `... -o out.json -of json` then `jq -r '.results[]\|"\(.input.FUZZ) \(.status)"' out.json` | Save results, then print clean (no progress spam) |

> A `301` redirect -> add a trailing `/` or use `curl -L`. An empty "Welcome"
> page -> the content is in subdomains or directories.

## 7. Crawling — ReconSpider (active)

| Command | What it does |
|---|---|
| `sudo apt install python3-scrapy` | Install Scrapy (ReconSpider's engine) |
| `python3 ReconSpider.py http://domain.htb:PORT` | Crawl the site -> `results.json` |
| `cat results.json \| jq '.emails'` | Found emails (OSINT, username patterns) |
| `cat results.json \| jq '.comments'` | **HTML comments** — most valuable: versions, keys, TODOs |
| `cat results.json \| jq '.js_files'` | JS files — endpoints, hidden paths, hardcoded keys |

**9 keys:** emails, links, external_files, js_files, form_fields, images,
videos, audio, comments. Most valuable: **comments, js_files, emails**.

## 8. Search engine & web archives (passive)

| Dork / Method | What it does |
|---|---|
| `site:target.com inurl:login` | Login pages |
| `site:target.com filetype:pdf` / `filetype:sql` | Exposed documents / DB backups |
| `site:target.com (ext:conf OR ext:env)` | Config / secret files |
| `intext:"password"` · `cache:` · `" "` · `-` | In body / cached / exact phrase / exclude |
| web.archive.org (bare domain, no `www`) | Wayback: old versions of the site |
| `waybackurls target.com \| sort -u` | All archived URLs |

> GHDB = Google Hacking Database (exploit-db.com). The Wayback Machine may still
> hold deleted old paths (`/admin`, `backup`) and subdomains.

## 9. Automation — FinalRecon

| Command | What it does |
|---|---|
| `./finalrecon.py --headers --whois --url http://domain.htb` | Selected modules |
| `./finalrecon.py --full --url http://domain.htb` | Full recon (headers, ssl, whois, crawl, dns, sub, dir, wayback, ports) |

Other frameworks: **Recon-ng**, **theHarvester** (emails/subdomains),
**SpiderFoot** (OSINT, web UI).

---

## Key lessons (common mistakes)

- Use a **large wordlist** for vhost brute-force — small lists miss subdomains.
- **Subdomains chain** — if you find one, brute-force under it.
- Empty "Welcome" page -> content is in subdomains or directories.
- `robots.txt` can be a decoy — the real data is often in the crawl.
- `301` redirect -> trailing `/` or `curl -L`.
- Silence ffuf spam with `-s`, or `-o file -of json` + `jq`.
- zsh `event not found` error -> the `!` character; use single quotes.
- Public IP:port target -> no VPN needed. A `10.129.x` HTB machine -> use the matching VPN.
- A version match is **not** proof of exploitability — it's a signal to check.
- **Authorised targets only.**
