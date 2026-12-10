---
slug: nemesiis
name: NemesIIS (IIS and ASP.NET remote code execution)
aliases: []
cves: [CVE-2026-142748]
summary: "A flaw in Microsoft's .NET Framework lets an outsider run code on an IIS web server running classic ASP.NET with one request and no login; Microsoft fixed it on 8 Dec 2026."
attack: rce
status: draft
published: 2026-12-09
evidence_as_of: 2026-12-10
review_until: 2026-12-24
leadership_quote: "Risk: a flaw in Microsoft IIS with classic ASP.NET lets an outsider take over a web server with one request, no login. Attacks: mass exploitation reported since 9 Dec; in CISA KEV. Action: put a WAF rule in front of internet-facing IIS now, install the December .NET Framework update, then check for compromise."
tier_reason: "No login, default setup, a public one-request exploit, and attacks reported on hundreds of servers since 9 Dec: Emergency."
would_change:
  - "The internal placement moves up if attackers are seen using it from inside networks"
affected:
  - product: ".NET Framework 4.8.1 and 3.5 (Win 10, 11, Server 2022, 2025)"
    vulnerable: "Before 4.8.9366.0 and 2.0.50727.9192"
    fixed: "December 2026 .NET Framework update"
  - product: ".NET Framework 4.8 and 3.5 (Windows 10, Server 2016 to 2022)"
    vulnerable: "Before 4.8.4813.0 and 2.0.50727.9077 or .8990"
    fixed: "December 2026 .NET Framework update"
  - product: ".NET Framework 4.6.2 to 4.7.2 (Win 10, Server 2016, 2019)"
    vulnerable: "Before 4.7.4152.0"
    fixed: "December 2026 .NET Framework update"
applies_check:
  - question: Do you run IIS with ASP.NET on .NET Framework (not ASP.NET Core)?
    how_to_check: "Check Server Manager for the `Web-Asp-Net45` or `Web-Asp-Net` feature, or run `Get-WindowsFeature Web-Asp*`. Exchange, WSUS and RD Web Access run on it. ASP.NET Core and .NET 5 or later are not affected."
  - question: Is any of those IIS servers reachable from the internet?
    how_to_check: "List internet-facing Windows web servers, including Outlook on the web, RD Web Access and line-of-business sites."
placements:
  - name: IIS with classic ASP.NET reachable from the internet
    facts: { reachable: true, no_login: true, impact: critical, exploited: true, public_exploit: true }
    why:
      - One web request, no login; default IIS with ASP.NET is affected (researchers).
      - Exploited since 9 Dec (reported); in CISA KEV.
    tier: 1
    action: Turn on a WAF rule now, install the December .NET Framework update and restart, then hunt for compromise.
  - name: IIS reachable only from internal networks
    facts: { reachable: false, no_login: true, impact: critical }
    why:
      - Not reachable from the internet; no attacks from inside networks reported.
    tier: 4
    action: Patch in your normal cycle.
mitigations:
  - title: Install the December .NET Framework update and restart
    limitation: Needs a restart; each Windows version has its own update package
    role: fix
    official_guides: ["https://www.aikido.dev/blog/nemesiis"]
    confidence: vendor-stated
  - title: Turn on WAF rules for NemesIIS
    limitation: "Known patterns only; no help for traffic that bypasses the WAF"
    role: stopgap
    official_guides: ["https://www.akamai.com/blog/security-research/cve-2026-142748-unauthenticated-rce-nemesiis"]
    confidence: vendor-stated
evidence:
  - label: CVE record
    text: "Microsoft's CVE record (8 Dec): code injection in .NET Framework lets an unauthorised attacker run code over a network. CVSS 9.8, no privileges or user action; exploit maturity unproven; official fix. CISA's assessment: exploitation none, automatable. The MSRC page did not load."
    as_of: 2026-12-09
    source_url: https://cveawg.mitre.org/api/cve/CVE-2026-142748
    confidence: vendor-stated
  - label: Public exploit code
    text: "Searchlight Cyber's full write-up (9 Dec) publishes a complete one-request exploit: path traversal, path and query confusion, then code injection through the VB compiler. The Hacker News reports a working exploit was released with it."
    as_of: 2026-12-10
    source_url: https://www.slcyber.io/research/nemesiis-writeup
    confidence: reported
  - label: Exploit evidence
    text: "Field Effect (9 Dec): its MDR saw command execution through IIS worker processes at more than a dozen unrelated organisations in under three hours, starting the day after disclosure; near-identical tests, one server probed for writable web folders; no web shells seen yet."
    as_of: 2026-12-10
    source_url: https://fieldeffect.com/blog/mass-exploitation-nemesiis-cve-2026-142748
    confidence: reported
  - label: CISA KEV
    text: "Added to CISA KEV on 9 Dec 2026, due 12 Dec (SQ Magazine KEV tracker; the CISA catalogue itself was not opened)."
    as_of: 2026-12-10
    source_url: https://sqmagazine.co.uk/kev-tracker/
    confidence: reported
  - label: Observed attacker activity
    text: "Reuters via Communications Today (10 Dec): the UK NCSC says it is aware of active exploitation; Huntress reports attacks on about 400 IIS servers at 200 organisations. Rapid7 confirms exploitation, with machine keys taken and Cobalt Strike in some cases (ACSM 10 Dec). NCSC and Rapid7 pages not opened."
    as_of: 2026-12-10
    source_url: https://www.communicationstoday.co.in/uk-warns-of-active-exploitation-of-critical-microsoft-software-flaw/
    confidence: reported
  - label: Affected setups
    text: "Searchlight: a default web.config uses legacy path handling, needed for the exploit; most apps target below 4.6.2; any .aspx page in VB or with no language set works. Code runs as the IIS worker process; OWA as SYSTEM is reported."
    as_of: 2026-12-09
    source_url: https://www.cyberkendra.com/2026/12/cve-2026-142748-nemesiis-iis-aspnet-rce.html
    confidence: reported
  - label: WAF rules
    text: "Akamai App & API Protector Rapid Rule 3000993 detects the path patterns (8 Dec); its default action is not stated. A Cloudflare rule is reported but not found in its changelog."
    as_of: 2026-12-09
    source_url: https://www.akamai.com/blog/security-research/cve-2026-142748-unauthenticated-rce-nemesiis
    confidence: vendor-stated
timeline:
  - { event: "Searchlight Cyber reports the flaw to Microsoft", date: 2026-12-02, source_url: "https://www.slcyber.io/research/nemesiis", confidence: reported }
  - { event: "Microsoft publishes the CVE and fixed .NET Framework updates", date: 2026-12-08, source_url: "https://cveawg.mitre.org/api/cve/CVE-2026-142748", confidence: vendor-stated }
  - { event: "Searchlight Cyber discloses NemesIIS", date: 2026-12-08, source_url: "https://www.slcyber.io/research/nemesiis", confidence: reported }
  - { event: "Searchlight Cyber publishes its full write-up with exploit steps", date: 2026-12-09, source_url: "https://www.slcyber.io/research/nemesiis-writeup", confidence: reported }
  - { event: "Akamai publishes a WAF rule", date: 2026-12-08, source_url: "https://www.akamai.com/blog/security-research/cve-2026-142748-unauthenticated-rce-nemesiis", confidence: vendor-stated }
  - { event: "First attacks reported (Field Effect)", date: 2026-12-09, source_url: "https://fieldeffect.com/blog/mass-exploitation-nemesiis-cve-2026-142748", confidence: reported }
  - { event: "Added to CISA KEV", date: 2026-12-09, source_url: "https://sqmagazine.co.uk/kev-tracker/", confidence: reported }
changes:
  - date: 2026-12-10
    reason: "Exploitation now reported by Field Effect, Huntress, Rapid7 and the UK NCSC, and the flaw is in CISA KEV; tiers unchanged."
    source_url: https://fieldeffect.com/blog/mass-exploitation-nemesiis-cve-2026-142748
were_you_hit:
  assume_compromise_when: "An internet-facing IIS server that was unpatched shows unexplained processes started by w3wp.exe or new files in web folders."
  check:
    - "IIS and WAF logs for URL paths with traversal sequences or Unicode quote characters"
    - "Child processes of w3wp.exe, such as cmd.exe or powershell.exe"
  rotate:
    - "ASP.NET machineKey values and secrets held by the affected sites, if signs are found"
sources:
  - { title: "CVE-2026-142748 record (CVE Services API)", url: "https://cveawg.mitre.org/api/cve/CVE-2026-142748", accessed: 2026-12-09 }
  - { title: "Searchlight Cyber: NemesIIS, pre-authentication RCE in Microsoft IIS and ASP.NET Framework", url: "https://www.slcyber.io/research/nemesiis", accessed: 2026-12-09 }
  - { title: "Searchlight Cyber: NemesIIS full technical write-up", url: "https://www.slcyber.io/research/nemesiis-writeup", accessed: 2026-12-09 }
  - { title: "HuggingNews: NemesIIS exploit code goes public as active attacks target Microsoft servers", url: "https://huggingnews.com/cybersecurity/nemesiis-exploit-code-goes-public-as-active-attacks-target-microsoft-ser-708a1e83", accessed: 2026-12-09 }
  - { title: "Akamai: Defending against unauthenticated RCE (NemesIIS) in Microsoft IIS and ASP.NET", url: "https://www.akamai.com/blog/security-research/cve-2026-142748-unauthenticated-rce-nemesiis", accessed: 2026-12-09 }
  - { title: "watchTowr: NemesIIS (CVE-2026-142748), RCE in Microsoft IIS", url: "https://watchtowr.com/intelligence/nemesiis-microsoft-iis-remote-code-execution-cve-2026-142748/", accessed: 2026-12-09 }
  - { title: "Aikido: NemesIIS affected versions and how to fix it", url: "https://www.aikido.dev/blog/nemesiis", accessed: 2026-12-09 }
  - { title: "eSentire: NemesIIS critical .NET Framework vulnerability", url: "https://www.esentire.com/security-advisories/nemesiis-critical-net-framework-vulnerability-cve-2026-142748", accessed: 2026-12-09 }
  - { title: "Cyber Kendra: NemesIIS pre-auth RCE in IIS and ASP.NET", url: "https://www.cyberkendra.com/2026/12/cve-2026-142748-nemesiis-iis-aspnet-rce.html", accessed: 2026-12-09 }
  - { title: "The Hacker News: Microsoft patches record 1,329 security flaws", url: "https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html", accessed: 2026-12-09 }
  - { title: "Field Effect: Mass exploitation of NemesIIS against IIS servers", url: "https://fieldeffect.com/blog/mass-exploitation-nemesiis-cve-2026-142748", accessed: 2026-12-10 }
  - { title: "Communications Today (Reuters): UK warns of active exploitation of critical Microsoft software flaw", url: "https://www.communicationstoday.co.in/uk-warns-of-active-exploitation-of-critical-microsoft-software-flaw/", accessed: 2026-12-10 }
  - { title: "Australian Cyber Security Magazine: Rapid7 confirms active exploitation of critical Microsoft .NET vulnerability", url: "https://australiancybersecuritymagazine.com.au/rapid7-confirms-active-exploitation-of-critical-microsoft-net-vulnerability/", accessed: 2026-12-10 }
  - { title: "SQ Magazine: CISA KEV tracker", url: "https://sqmagazine.co.uk/kev-tracker/", accessed: 2026-12-10 }
  - { title: "The Hacker News: Critical Microsoft ASP.NET flaw enables unauthenticated RCE via one HTTP request", url: "https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html", accessed: 2026-12-10 }
---

Microsoft's own advisory page did not load, so the affected builds come from Microsoft's CVE record and the update numbers from Aikido's table. Attackers are reported taking ASP.NET machine keys, so patching alone may not remove access: rotate keys on any server that was exposed and unpatched. Microsoft also publishes Azure WAF custom rules (reported); Akamai's rule is the only one opened here.
