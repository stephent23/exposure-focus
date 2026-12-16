---
slug: vmware-vmsa-2026-0011
name: VMware vCenter and ESX critical flaws (VMSA-2026-0011)
aliases: []
cves: [CVE-2026-123903, CVE-2026-123910, CVE-2026-123911]
related_cves: [CVE-2026-123890]
summary: "A vCenter flaw lets anyone who can reach it skip the login, and two ESX flaws allow host takeover over the network. Fixes are out, and the vCenter flaw is now exploited."
attack: auth-bypass
status: draft
published: 2026-11-25
evidence_as_of: 2026-12-16
review_until: 2026-12-30
leadership_quote: "Risk: a vCenter flaw gives an outsider control of vCenter sign-in, and two ESX flaws allow host takeover. Attacks: the vCenter flaw is in CISA KEV and one attack is reported. Action: take vCenter off the internet and user networks, then update vCenter and every ESX host."
tier_reason: "On a management network it is Prioritised: vCenter is exploited and a high-value target. vCenter reachable from the internet or user networks is an architectural flaw and is Emergency."
would_change:
  - "Exposed ESX moves up if attacks or a working public exploit for the ESX flaws are reported"
affected:
  - product: vCenter Server 9.1 and 9.0
    vulnerable: "Before 9.1.2 and 9.0.2.0300 (reported)"
    fixed: "9.1.2, 9.0.2.0300"
  - product: vCenter Server 8.0 and VCF 5.x
    vulnerable: "Before 8.0 U3m and VCF 5.2.5 (reported)"
    fixed: "8.0 U3m, VCF 5.2.5"
  - product: vCenter Server 7.0
    vulnerable: "Fix only via Broadcom Support with extended support (reported)"
  - product: ESX 9.1, 9.0 and 8.0
    vulnerable: "Before 9.1.2, 9.0.2.0200 and 8.0 U3m (reported)"
    fixed: "9.1.2, 9.0.2.0200, 8.0 U3m"
applies_check:
  - question: Do you run VMware vCenter Server, ESX or VMware Cloud Foundation?
    how_to_check: "In the vSphere Client check each vCenter's Summary tab and each host's build number against the affected table."
  - question: Can anything outside the management network reach vCenter or ESX?
    how_to_check: "Check firewall rules for vCenter (`443`, `5480`) and ESX management interfaces, including access from user networks, VPN users and remote-access tools."
placements:
  - name: vCenter and ESX on a restricted management network only
    facts: { reachable: false, high_value_target: true, exploited: true, no_login: true, impact: critical }
    why:
      - vCenter is exploited and a high-value target, so it is rated as if reachable, capped at Prioritised.
    tier: 3
    action: Update vCenter and ESX sooner than your normal cycle.
  - name: vCenter reachable from the internet or user networks
    facts: { reachable: true, no_login: true, exploited: true, impact: critical }
    why:
      - No login needed; the result is control of vCenter sign-in.
      - In CISA KEV; one attack is reported.
    tier: 1
    action: "Exposure is an architectural flaw: move vCenter onto a management network, then update to a fixed build now."
  - name: ESX reachable from beyond the management network
    facts: { reachable: true, no_login: true, impact: critical }
    why:
      - Host takeover over the network; no attacks or public exploit reported.
    tier: 3
    action: "Exposure is an architectural flaw: restrict ESX to a management network, then patch sooner than your normal cycle."
mitigations:
  - title: Update vCenter and every ESX host to fixed builds
    limitation: "vCenter 7.0 needs Broadcom Support; does not undo access gained before"
    role: fix
    official_guides: ["https://www.rescana.com/post/vmware-vcenter-cve-2026-123903-auth-bypass-and-esx-code-execution-patch-now"]
    confidence: reported
  - title: Restrict vCenter and ESX to a management network
    limitation: "Attackers already inside can still reach them; ESX rule KB 463535 is partial"
    role: stopgap
    official_guides: ["https://www.rescana.com/post/vmware-vcenter-cve-2026-123903-auth-bypass-and-esx-code-execution-patch-now"]
    confidence: reported
evidence:
  - label: Vendor advisory
    text: "Per The Hacker News (24 Nov), Broadcom's VMSA-2026-0011 fixes 23 flaws across ESX, vCenter, Workstation, Fusion and Avi. CVE-2026-123903 (CVSS 9.8) is an authentication bypass in the vCenter Directory Service exploitable by anyone with network access to vCenter; Broadcom says it is distinct from CVE-2026-123890. No workaround is listed for vCenter. Broadcom's advisory could not be opened, so this is reported."
    as_of: 2026-11-25
    source_url: https://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html
    confidence: reported
  - label: ESX flaws
    text: "Rescana (24 Nov) says CVE-2026-123910 and CVE-2026-123911 (both CVSS 9.8) are a heap out-of-bounds write and a use-after-free in the ESX I/O filter service. Broadcom's ESX 8 interim workaround, KB 463535, is a firewall rule letting only vCenter reach that service, which Broadcom says only partly addresses the issues. No attacks on the ESX flaws are reported as of 16 Dec. Not confirmed from Broadcom."
    as_of: 2026-12-16
    source_url: https://www.rescana.com/post/vmware-vcenter-cve-2026-123903-auth-bypass-and-esx-code-execution-patch-now
    confidence: reported
  - label: CISA KEV
    text: "CVE-2026-123903 was added to CISA KEV on 15 Dec 2026 with a federal due date of 18 Dec (SecurityOnline, Cyber Security News). The CISA alert and catalogue could not be opened."
    as_of: 2026-12-16
    source_url: https://securityonline.info/cisa-kev-catalog-vmware-vcenter-onlyoffice/
    confidence: reported
  - label: Exploit evidence
    text: "The Register (15 Dec, via Cyber Security News) reports an attacker took over the vCenter SSO directory and stole the private key that signs login tokens. Hive Pro (summarised by Unbiased Headlines) says an AI-assisted actor used a public GitHub proof of concept against an internet-facing vCenter 8.0 from 29 Nov, created an admin account and took the STS signing and Kerberos keys. Broadcom has not commented on attacks in these reports."
    as_of: 2026-12-16
    source_url: https://cybersecuritynews.com/vmware-vcenter-vulnerability-cve-2026-123903/
    confidence: reported
  - label: High-value target
    text: "vCenter and ESX run the virtual estate, so they count as virtualisation management. The earlier vCenter flaw CVE-2026-123890 was exploited by a state-backed group after it got inside networks (see the VMSA-2026-0009 verdict)."
    as_of: 2026-11-25
    source_url: https://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html
    confidence: reported
timeline:
  - { event: "Broadcom publishes VMSA-2026-0011 with fixes", date: 2026-11-24, source_url: "https://www.rescana.com/post/vmware-vcenter-cve-2026-123903-auth-bypass-and-esx-code-execution-patch-now", confidence: reported }
  - { event: "First reported exploitation of CVE-2026-123903", date: 2026-11-29, source_url: "https://unbiasedheadlines.com/article/cisa-flags-exploited-vmware-vcenter-flaw-after-hive-pro-details-ai-assisted", confidence: reported }
  - { event: "CVE-2026-123903 added to CISA KEV", date: 2026-12-15, source_url: "https://securityonline.info/cisa-kev-catalog-vmware-vcenter-onlyoffice/", confidence: reported }
changes:
  - date: 2026-12-16
    placement: vCenter reachable from the internet or user networks
    from_tier: 3
    to_tier: 1
    reason: "CISA added CVE-2026-123903 to KEV and an attack is reported; vCenter is now rated apart from ESX, which has no reported attacks."
    source_url: https://cybersecuritynews.com/vmware-vcenter-vulnerability-cve-2026-123903/
  - date: 2026-12-16
    placement: vCenter and ESX on a restricted management network only
    from_tier: 4
    to_tier: 3
    reason: "vCenter is now exploited and is a high-value target, so the restricted placement rises to the Prioritised cap."
    source_url: https://securityonline.info/cisa-kev-catalog-vmware-vcenter-onlyoffice/
were_you_hit:
  assume_compromise_when: "An unpatched vCenter was reachable from the internet or user networks after 24 Nov 2026."
  check:
    - "Review SSO users and the Administrators group for accounts no one created (Hive Pro reports one named svcmon)"
    - "Review vCenter SSO and directory logs for unexpected logins since 24 Nov"
  rotate:
    - "The vCenter STS signing certificate and administrator passwords, since stolen keys survive patching (reported)"
sources:
  - { title: "The Hacker News: VMware vCenter hit by another critical 9.8-rated auth bypass flaw", url: "https://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html", accessed: 2026-11-25 }
  - { title: "Rescana: VMware vCenter auth bypass CVE-2026-123903 and ESX code execution flaws", url: "https://www.rescana.com/post/vmware-vcenter-cve-2026-123903-auth-bypass-and-esx-code-execution-patch-now", accessed: 2026-11-25 }
  - { title: "Cohash: VMSA-2026-0011, vCenter and every ESX host need patching", url: "https://cohash.com/blog/vmware-vmsa-2026-0011-vcenter-esx-cve-2026-123903", accessed: 2026-11-25 }
  - { title: "Cyber Security News: CISA warns of critical VMware vCenter vulnerability exploited in attacks", url: "https://cybersecuritynews.com/vmware-vcenter-vulnerability-cve-2026-123903/", accessed: 2026-12-16 }
  - { title: "SecurityOnline: CISA adds exploited vCenter and ONLYOFFICE flaws to KEV", url: "https://securityonline.info/cisa-kev-catalog-vmware-vcenter-onlyoffice/", accessed: 2026-12-16 }
  - { title: "Unbiased Headlines: CISA flags exploited vCenter flaw after Hive Pro details AI-assisted break-in", url: "https://unbiasedheadlines.com/article/cisa-flags-exploited-vmware-vcenter-flaw-after-hive-pro-details-ai-assisted", accessed: 2026-12-16 }
  - { title: "NHS England Digital cyber alert CC-4903: VMSA-2026-0011", url: "https://digital.nhs.uk/cyber-alerts/2026/cc-4903", accessed: 2026-12-16 }
---

Broadcom's advisory, the CVE record and CISA's catalogue could not be opened, so the facts and versions come from press and research blogs and are marked reported. ESX build numbers: 9.1.2.0-25946735, 9.0.2.0200-25953133 and 80U3m-25926933 (Rescana). No WAF rule applies to a management interface.
