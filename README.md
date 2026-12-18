### Jaylin Halteman
**IT & Security Engineering · Incident Response · Windows/M365 Internals & Network Diagnostics**

[jaylin.tech](https://jaylin.tech) · [notes.jaylin.tech](https://notes.jaylin.tech) · [LinkedIn](https://www.linkedin.com/in/jaylin-halteman-7353531a8/) · [jaylin@jaylin.tech](mailto:jaylin@jaylin.tech)

I lead IT and security escalations, investigate infrastructure and identity incidents, and turn the findings into repeatable defensive tooling.

#### Selected Write-Ups
- **[Surviving NemesIIS & IIS2Bleed](https://notes.jaylin.tech/pages/nemesiis-iis2bleed-live-ir-field-notes.html)** — Live fleet triage across six Windows Server IIS/RDS hosts (`AutoGenKeyV4`, `/RDWeb` hardening, native Defender-only forensics).
- **[Cloud Identity & M365 Persistence Auditing](https://notes.jaylin.tech/pages/auditing-m365-entra-id-persistence-oauth-tokens-mailbox-rules.html)** — Entra ID refresh-token revocation gaps, illicit OAuth grants, hidden Exchange rules, and endpoint PRT telemetry.
- **[Active Directory Trust & Kerberos Forensics](https://notes.jaylin.tech/pages/auditing-ad-machine-trust-lsa-secrets-kerberos-powershell.html)** — Zero-mutation LSA `$MACHINE.ACC` reads via `SeBackupPrivilege`, `0x3e7` ticket inspection, and raw UDP CLDAP probes.
- **[Snowflake-Inspired WebRTC Proxy Lab (Parts 1–3)](https://notes.jaylin.tech/pages/a-snowflake-inspired-webrtc-proxy-poc-for-filter-evasion-part-3.html)** — Forward-proxy boundaries, TURN/TURNS inspection telemetry, and Suricata/EDR detection rules.

*All 11 investigations & build logs → [notes.jaylin.tech](https://notes.jaylin.tech)*

#### Stack
`PowerShell (Win32 P/Invoke, ADSI, Graph)` · `Go` · `Python` · `Active Directory / Entra ID` · `Suricata / Zeek / PCAP` · `UniFi / VoIP`
