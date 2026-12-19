# HTB Academy — Information Gathering (Web Edition)

**Type:** methodology write-up (approach & lessons)
**Note:** No flags, answers, or credential values are included — this documents
*how* I approached it, not the solution key.

## Overview

The module covers the full web reconnaissance workflow: WHOIS, DNS, subdomain
and virtual-host enumeration, fingerprinting, `robots.txt` analysis, crawling,
search-engine discovery, and the Wayback Machine. The skills assessment ties
all of these together.

## Approach

### 1. Enumeration & setup
- Confirmed connectivity to the target and mapped the host in `/etc/hosts`.
- Grabbed banners with `curl -I` to identify the web server software.
- Looked up the public domain's registrar details with `whois`.

### 2. Virtual-host discovery
- The main host served only a placeholder page — a strong hint that the real
  content lived elsewhere.
- Brute-forced virtual hosts with `ffuf`, sending a fuzzed `Host:` header.
- **Key lesson:** a small wordlist returned nothing. Switching to a **large**
  subdomain list revealed the hidden vhost. Wordlist choice matters.

### 3. Chaining subdomains
- After discovering the first subdomain, I added it to `/etc/hosts` and
  enumerated **under** it, which revealed a second, deeper subdomain.
- **Key lesson:** subdomains form a chain — each discovery can expose the next.

### 4. Content analysis
- Reviewed `robots.txt` on the discovered host, which pointed to a hidden
  directory (worth remembering: `robots.txt` can also be a decoy).
- Used the crawler (ReconSpider / Scrapy) to spider the site and inspected the
  `emails` and `comments` fields of the output.
- **Key lesson:** the most useful data was sitting in **HTML comments** that a
  developer had left behind — crawling, not just directory brute-forcing, is
  what surfaced it.

## Lessons learned

1. Don't assume the main site is the whole story — enumerate subdomains.
2. Wordlist size and quality are decisive for subdomain/vhost brute-forcing.
3. Subdomains chain; re-enumerate under each new discovery.
4. `robots.txt` is a hint, sometimes a decoy — always crawl as well.
5. HTML comments and JS files frequently leak sensitive information.
6. Recon rewards patience and careful note-taking over speed.

## Tools used

`whois` · `dig` · `curl` · `ffuf` · `gobuster` · `ReconSpider (Scrapy)` · `jq`

---

*Practised on an authorised HTB Academy lab target. No answer keys included,
in line with HTB Academy's content policy.*
