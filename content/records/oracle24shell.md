---
slug: oracle24shell
name: Oracle24Shell (Oracle Database XML DB)
aliases: []
cves: [CVE-2026-127507]
related_cves: [CVE-2026-127506, CVE-2026-127508]
summary: "A flaw in Oracle Database lets anyone who can reach its network listener, and knows a database name, run commands on the server without logging in."
attack: rce
status: published
published: 2026-12-18
evidence_as_of: 2026-12-18
review_until: 2027-01-01
leadership_quote: "Risk: anyone who can reach an Oracle database over the network could take over its server without a login. Attacks: none confirmed; exploit code is public for one free Linux edition and scanning has begun. Action: keep databases off the internet and untrusted networks, then install Oracle's December update."
tier_reason: "Full takeover with no login, but public exploit code fits one free edition and no attack is confirmed, so an exposed database is Urgent, not Emergency."
would_change:
  - "Moves up if attacks are confirmed or a reliable exploit for 19c or other commercial releases appears"
affected:
  - product: Oracle Database 19c
    vulnerable: "19.3 to 19.32"
    fixed: "19.33 or later"
  - product: Oracle Database 21c
    vulnerable: "21.3 to 21.24"
    fixed: "December 2026 security update"
  - product: Oracle Database 23ai and 26ai, including Free
    vulnerable: "23.4.0 to 23.26.3"
    fixed: "23.26.4 or later"
applies_check:
  - question: Do you run Oracle Database, including the Free edition or copies inside other products?
    how_to_check: "Run `$ORACLE_HOME/OPatch/opatch lsinventory` on each server and compare the patches with Oracle's December 2026 advisory. Releases older than 19c are out of support and get no fix."
  - question: Can the internet or untrusted networks reach a database listener?
    how_to_check: "Test TCP 1521, or your listener port, from outside and from user networks. Run `lsnrctl status` and look for a service name ending in XDB. A web scan can miss this route."
placements:
  - name: Database listener reachable from the internet or untrusted networks
    facts: { reachable: true, no_login: true, public_exploit: true, impact: critical }
    why:
      - No login; only a database name is needed.
      - Exploit code is public, for one free Linux build.
      - Scanning is seen, but no successful attack.
    tier: 2
    action: "Limit the listener to trusted clients, then install Oracle's December update sooner than your normal cycle."
  - name: Database listener reachable only by trusted internal systems
    facts: { reachable: false, no_login: true, public_exploit: true, impact: critical }
    why:
      - Outsiders cannot reach it, and no attacks are reported.
    tier: 4
    action: Install Oracle's December update in your normal cycle.
mitigations:
  - title: Install Oracle's December 2026 database update
    limitation: "Releases older than 19c get no fix; move them to a supported one"
    role: fix
    official_guides: ["https://www.oracle.com/security-alerts/cspudec2026.html"]
    confidence: vendor-stated
  - title: Limit the listener to trusted clients
    limitation: "Trusted clients can still reach the flaw; a web firewall does not cover it"
    role: stopgap
    official_guides: ["https://www.oracle24shell.com/"]
    confidence: reported
evidence:
  - label: Vendor advisory
    text: "Oracle's December 2026 update: CVE-2026-127507 in XML Database, remotely exploitable without authentication, CVSS 9.8. Affects 19.3 to 19.32, 21.3 to 21.24 and 23.4.0 to 23.26.3."
    as_of: 2026-12-18
    source_url: https://www.oracle.com/security-alerts/cspudec2026.html
    confidence: vendor-stated
  - label: Researcher demonstration
    text: "Xint, which found the flaw, published a write-up and a video of commands run as the oracle account on a default Oracle Database Free 23.26.3 for Linux. The attacker needs the listener (TCP 1521 by default) and a database name."
    as_of: 2026-12-18
    source_url: https://www.oracle24shell.com/
    confidence: reported
  - label: Public exploit code
    text: "A public GitHub exploit claims command execution on Oracle Database Free 23.26.3 for Linux. Its author says about 1 in 32 connections line up and other builds need their own addresses. Not independently tested."
    as_of: 2026-12-18
    source_url: https://github.com/dinosn/CVE-2026-127507
    confidence: reported
  - label: Observed attacker activity
    text: "Lupovis (17 Dec) saw scanning that matches the public code from 16 Dec, none of it past the vulnerability check, and says the exploit author describes 19c as not yet exploitable. No successful attack is reported and it is not in CISA KEV."
    as_of: 2026-12-18
    source_url: https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch
    confidence: reported
timeline:
  - { event: "Oracle publishes the December update", date: 2026-12-15, source_url: "https://www.oracle24shell.com/", confidence: reported }
  - { event: "First public exploit code appears on GitHub", date: 2026-12-16, time: "08:40", source_url: "https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch", confidence: reported }
  - { event: "First scanning that matches the public code", date: 2026-12-16, time: "18:25", source_url: "https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch", confidence: reported }
sources:
  - { title: "Oracle Critical Security Patch Update, December 2026", url: "https://www.oracle.com/security-alerts/cspudec2026.html", accessed: 2026-12-18 }
  - { title: "Xint: Oracle24Shell disclosure", url: "https://www.oracle24shell.com/", accessed: 2026-12-18 }
  - { title: "Tenable: questions about Oracle24Shell", url: "https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution", accessed: 2026-12-18 }
  - { title: "Lupovis: Oracle24Shell scanning and exploit status", url: "https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch", accessed: 2026-12-18 }
  - { title: "GitHub: public exploit code for CVE-2026-127507", url: "https://github.com/dinosn/CVE-2026-127507", accessed: 2026-12-18 }
  - { title: "Upwind: Oracle24Shell patch levels", url: "https://www.upwind.io/blog/mdr/oracle24shell-the-24-year-old-oracle-database-rce-and-what-your-patch-level-really-means", accessed: 2026-12-18 }
---

The December update also fixes two database flaws that need a login (CVE-2026-127506 and CVE-2026-127508). They still affect some releases listed as fixed here, such as 19.33, so install the full update.
