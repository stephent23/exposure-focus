---
slug: nemesiis
name: NemesIIS (IIS and ASP.NET remote code execution)
aliases: []
cves: [CVE-2026-142748]
summary: "A flaw in Microsoft's .NET Framework lets an outsider run code on an IIS web server running classic ASP.NET with one request and no login; Microsoft fixed it on 8 Dec 2026."
attack: rce
status: draft
published: 2026-12-09
evidence_as_of: 2026-12-09
review_until: 2026-12-23
leadership_quote: "Risk: a flaw in Microsoft IIS with classic ASP.NET lets an outsider take over a web server with one request, no login. Attacks: full exploit details are public; attacks are reported but unconfirmed. Action: put a WAF rule in front of internet-facing IIS now, then install the December .NET Framework update."
tier_reason: "No login, default setup, and the researchers published a working one-request exploit on 9 Dec, so attacks are expected: Emergency."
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
    facts: { reachable: true, no_login: true, impact: critical, exploitation_imminent: true }
    why:
      - One web request, no login; default IIS with ASP.NET is affected (researchers).
      - Full exploit steps published 9 Dec; attacks reported, unconfirmed.
    tier: 1
    action: Turn on a WAF rule now, then install the December .NET Framework update and restart.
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
  - label: Exploitation outlook
    text: "Searchlight Cyber's full write-up (9 Dec) publishes a complete one-request exploit: path traversal, path and query confusion, then code injection through the VB compiler. The steps look enough to reproduce it (inference)."
    as_of: 2026-12-09
    source_url: https://www.slcyber.io/research/nemesiis-writeup
    confidence: reported
  - label: Exploit evidence
    text: "A Searchlight researcher posted that public PoCs and attacks have been seen (via HuggingNews 9 Dec; the post was not opened). watchTowr reported no attacks as of 9 Dec. Not in CISA KEV."
    as_of: 2026-12-09
    source_url: https://huggingnews.com/cybersecurity/nemesiis-exploit-code-goes-public-as-active-attacks-target-microsoft-ser-708a1e83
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
---

Microsoft's own advisory page did not load, so the affected builds come from Microsoft's CVE record and the update numbers from Aikido's table. Emergency rests on the published one-request exploit; reported attacks are not yet confirmed by a second source or CISA. Akamai's rule is the only WAF rule confirmed; check that it blocks rather than logs.
