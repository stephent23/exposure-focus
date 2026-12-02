---
slug: react2shell
name: React2Shell (React Server Components remote code execution)
aliases: [React2Keys]
cves: [CVE-2025-55182]
summary: "A flaw in React Server Components, used by Next.js, lets an outsider run code on the server; exploited since Dec 2025, it was used in a campaign that stole secrets from 400 organisations."
attack: rce
status: published
published: 2026-12-02
evidence_as_of: 2026-12-02
review_until: 2026-12-16
leadership_quote: "Risk: an outsider can take over servers running React Server Components, such as Next.js App Router sites, and steal their secrets. Attacks: exploited since Dec 2025; a campaign reported 30 Nov 2026 stole over 50,000 credentials. Action: update, then rotate secrets."
tier_reason: "No login and continuing mass exploitation make exposed, unpatched apps Emergency; internal-only apps are Routine because attacks are reported only on internet-facing hosts."
would_change:
  - "Internal-only apps move up if attackers are reported using it from inside networks"
affected:
  - product: "react-server-dom-webpack, -parcel, -turbopack"
    vulnerable: "19.0.0, 19.1.0, 19.1.1, 19.2.0"
    fixed: "19.0.1, 19.1.2, 19.2.1; latest release also fixes later flaws"
  - product: Next.js with the App Router
    vulnerable: "15.x, 16.x, and 14.3.0-canary.77 or later canaries"
    fixed: "15.0.5, 15.1.9, 15.2.6, 15.3.6, 15.4.8, 15.5.7, 16.0.7"
  - product: "Other RSC frameworks (React Router, Waku, Vite, Parcel)"
    vulnerable: "When built on an affected react-server-dom package"
    fixed: "Update the react-server-dom packages"
applies_check:
  - question: Do you run React Server Components, for example Next.js with the App Router?
    how_to_check: "In each app run `npm ls next react-server-dom-webpack react-server-dom-turbopack react-server-dom-parcel`; a Next.js project with an `app/` folder uses the App Router."
placements:
  - name: Server-rendered React or Next.js app reachable from the internet
    facts: { reachable: true, exploited: true, no_login: true, impact: critical }
    why:
      - No login needed.
      - In CISA KEV since 5 Dec 2025.
      - A campaign in Nov 2026 stole cloud, AI and database secrets (reported).
    tier: 1
    action: Turn on a WAF rule now, update React and Next.js, then rotate every secret the server could read.
  - name: App reachable only from internal networks
    facts: { reachable: false, exploited: true, no_login: true, impact: critical }
    why:
      - Not reachable by outsiders.
      - Attacks are reported only on internet-facing hosts.
    tier: 4
    action: Update in your normal cycle.
mitigations:
  - title: Update React server packages and Next.js
    limitation: "Does not undo theft: rotate secrets and remove unknown SSH keys"
    role: fix
    official_guides: ["https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components", "https://github.com/vercel/next.js/security/advisories/GHSA-9qr9-h5gf-34mp"]
    confidence: vendor-stated
  - title: Turn on the WAF rule for CVE-2025-55182
    limitation: "Known patterns only; traffic that bypasses the WAF stays exposed"
    role: stopgap
    official_guides: ["https://developers.cloudflare.com/changelog/post/2025-12-03-emergency-waf-release/", "https://aws.amazon.com/security/security-bulletins/AWS-2025-030/"]
    confidence: vendor-stated
evidence:
  - label: Vendor advisory
    text: "React advisory GHSA-fv66-9v8q-g76r (3 Dec 2025): CVSS 10.0, unauthenticated remote code execution in react-server-dom-webpack, -parcel and -turbopack 19.0.0, 19.1.0, 19.1.1 and 19.2.0; fixed in 19.0.1, 19.1.2 and 19.2.1. React says apps whose React code does not use a server, or a framework that supports Server Components, are not affected."
    as_of: 2026-12-02
    source_url: https://github.com/facebook/react/security/advisories/GHSA-fv66-9v8q-g76r
    confidence: vendor-stated
  - label: Vendor advisory
    text: "Next.js advisory GHSA-9qr9-h5gf-34mp (3 Dec 2025): Next.js 15.x and 16.x using the App Router, and 14.3.0-canary.77 onward, are affected; fixed in 15.0.5, 15.1.9, 15.2.6, 15.3.6, 15.4.8, 15.5.7 and 16.0.7. React's post (updated 26 Jan 2026) lists later Next.js releases that also fix follow-up denial-of-service and source-exposure flaws."
    as_of: 2026-12-02
    source_url: https://github.com/vercel/next.js/security/advisories/GHSA-9qr9-h5gf-34mp
    confidence: vendor-stated
  - label: CISA KEV
    text: "The CVE record's CISA entry lists CVE-2025-55182 in the Known Exploited Vulnerabilities catalog from 5 Dec 2025, with exploitation marked active. CISA's catalog page itself did not load."
    as_of: 2026-12-02
    source_url: https://cveawg.mitre.org/api/cve/CVE-2025-55182
    confidence: vendor-stated
  - label: Observed attacker activity
    text: "BleepingComputer (30 Nov 2026) and SecurityWeek (1 Dec 2026), citing CloudSEK, report the automated React2Keys campaign: mass exploitation from 9 to 19 Nov 2026, over 50,000 credentials from more than 19,000 Next.js hosts at about 400 organisations, including cloud keys, AI provider keys, GitHub tokens and database credentials, with SSH keys planted for persistence. CloudSEK's report was not opened."
    as_of: 2026-12-02
    source_url: https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/
    confidence: reported
timeline:
  - { event: "Flaw reported to Meta", date: 2025-11-29, source_url: "https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components", confidence: vendor-stated }
  - { event: "React and Next.js disclose and release fixes", date: 2025-12-03, source_url: "https://github.com/facebook/react/security/advisories/GHSA-fv66-9v8q-g76r", confidence: vendor-stated }
  - { event: "Added to CISA KEV", date: 2025-12-05, source_url: "https://cveawg.mitre.org/api/cve/CVE-2025-55182", confidence: vendor-stated }
  - { event: "React2Keys mass exploitation begins (reported)", date: 2026-11-09, source_url: "https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/", confidence: reported }
  - { event: "React2Keys campaign made public", date: 2026-11-30, source_url: "https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/", confidence: reported }
were_you_hit:
  assume_compromise_when: "An affected app was reachable from the internet on a vulnerable version at any point since 3 Dec 2025."
  check:
    - "Unknown keys in authorized_keys on app hosts and containers"
    - "New cloud access keys, unusual cloud or AI-provider usage and billing"
  rotate:
    - "Cloud, AI-provider and database credentials, and GitHub tokens in the app's environment"
sources:
  - { title: "React: Critical security vulnerability in React Server Components", url: "https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components", accessed: 2026-12-02 }
  - { title: "GHSA-fv66-9v8q-g76r: Critical security vulnerability in React Server Components", url: "https://github.com/facebook/react/security/advisories/GHSA-fv66-9v8q-g76r", accessed: 2026-12-02 }
  - { title: "GHSA-9qr9-h5gf-34mp: RCE in React Server Components (Next.js)", url: "https://github.com/vercel/next.js/security/advisories/GHSA-9qr9-h5gf-34mp", accessed: 2026-12-02 }
  - { title: "CVE record CVE-2025-55182 (CVE Services API)", url: "https://cveawg.mitre.org/api/cve/CVE-2025-55182", accessed: 2026-12-02 }
  - { title: "Cloudflare: WAF release 2025-12-03 (emergency)", url: "https://developers.cloudflare.com/changelog/post/2025-12-03-emergency-waf-release/", accessed: 2026-12-02 }
  - { title: "AWS security bulletin AWS-2025-030", url: "https://aws.amazon.com/security/security-bulletins/AWS-2025-030/", accessed: 2026-12-02 }
  - { title: "BleepingComputer: AI-powered React2Keys campaign steals secrets from 400 organizations", url: "https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/", accessed: 2026-12-02 }
  - { title: "SecurityWeek: React2Keys campaign steals 50,000 credentials via React2Shell exploitation", url: "https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/", accessed: 2026-12-02 }
---

The flaw is a year old and was patched on 3 Dec 2025, but the React2Keys campaign shows unpatched internet-facing apps are still being harvested. Patching alone is not enough for an app that was exposed: stolen credentials and planted SSH keys keep working afterwards, so rotation and the checks above matter as much as the update.
