# 🛡️ Pi-hole Blocklist Catalog (December 2026)
## High-Quality, Actively Maintained DNS Blocklists for Pi-hole v6+

This catalogue provides a curated, actively maintained collection of DNS blocklists used to block **ads**, **tracking**, **malware**, **phishing**, **telemetry**, **scams**, **ransomware**, **cryptomining**, and **suspicious domains**.

All blocklists listed here are intended to be:

- Pi-hole v6+ compatible (hosts or domain lists)
- Served via HTTPS
- Actively maintained (updated within ~12–18 months)
- Trusted within the security & privacy community
- Screened for low false positives (unless explicitly noted)

---

## 📅 Changes This Month (December 2026)

### ✅ Added

| Name | URL | Categories | Why Added | Suggested Use |
|-----|-----|------------|-----------|---------------|
| HaGeZi Fake 🆕 | [link](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/fake.txt) | scam, phishing | Established, frequently updated fake-shop and fraud-domain feed; fills the gap left by BlocklistProject Scam. | Optional targeted scam protection; significant overlap with HaGeZi Multi and TIF |
| PhishDestroy Primary Active 🆕 | [link](https://cdn.jsdelivr.net/gh/phishdestroy/destroylist@main/rootlist/formats/primary_active/hosts.txt) | phishing, scam, malware | Maintained phishing/scam feed with DNS-validated active domains, published hosts format and false-positive reporting. | Optional phishing layer; review overlap with Phishing Army and CERT Polska |
| malware-filter URLhaus Hosts 🆕 | [link](https://malware-filter.gitlab.io/malware-filter/urlhaus-filter-hosts-online.txt) | malware | Public, regularly regenerated URLhaus-derived hosts feed without the individual abuse.ch Auth-Key required by the retired URLhaus download endpoint. | Small, time-sensitive malware-distribution layer; use hosts format, not the IP-containing domains variant |

### ❌ Removed

| Name | URL | Categories | Why Removed | Suggested Replacement |
|-----|-----|------------|------------|------------------------|
| BlocklistProject Crypto | [link](https://raw.githubusercontent.com/blocklistproject/Lists/master/crypto.txt) | crypto | Upstream project archived on 2026-10-27 and has become read-only; does not satisfy active-maintenance criteria. | Prigent Crypto and HaGeZi TIF |
| BlocklistProject Phishing | [link](https://raw.githubusercontent.com/blocklistproject/Lists/master/phishing.txt) | phishing | Upstream project archived on 2026-10-27, preventing ongoing list maintenance. | PhishDestroy Primary Active or Phishing Army Extended |
| BlocklistProject Ransomware | [link](https://raw.githubusercontent.com/blocklistproject/Lists/master/ransomware.txt) | ransomware | Upstream project archived on 2026-10-27; stale fixed-threat lists are less suitable for ransomware protection. | HaGeZi TIF, CERT Polska or RPiList Malware |
| BlocklistProject Scam | [link](https://raw.githubusercontent.com/blocklistproject/Lists/master/scam.txt) | scam | Upstream project archived on 2026-10-27 and has become read-only. | HaGeZi Fake or CERT Polska Warning List |

---

# 🧾 Legend & Reputation Scores

**Reputation Score (Rep)** — editorial judgement of source trust, maintenance and expected breakage; not a formal certification.  

- **10/10** — industry-leading, authoritative, highly trusted  
- **8–9/10** — strong, safe, actively maintained  
- **6–7/10** — aggressive or niche  

**🆕 NEW** — newly added to this catalogue in December 2026 (not necessarily newly published)  
**Entries** — current source-published totals or parsed domains/ABP blocking rules; `~` denotes a published estimate or independently observed snapshot rather than a freshly parsed count. Lists overlap, and Pi-hole gravity may use different totals.

---

# ⭐ Recommended Baseline Blocklists
### Choose ONE as your primary daily-use Pi-hole filtering base.

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| StevenBlack Unified Hosts | [link](https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts) | ads, malware, tracking | Unified hosts file combining multiple curated sources. | Steven Black | 2026-12-03 | **10/10** | 80,608 | Very low false positives; upstream unique-domain total |
| Hagezi Multi Normal | [link](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/multi.txt) | ads, malware, phishing, telemetry | Balanced multi-purpose DNS blocklist. | HaGeZi | 2026-12-07 | **10/10** | 158,894 | Balanced primary list; current upstream ABP-rule total |
| OISD Small | [link](https://small.oisd.nl) | ads, malware, tracking | Highly curated low-breakage DNS list. | OISD | 2026-12-07 | **10/10** | 64,757 | Recommended baseline; current upstream ABP-rule total |
| 1Hosts Lite | [link](https://badmojr.github.io/1Hosts/Lite/domains.txt) | ads, tracking | Lightweight DNS blocklist with minimal breakage. | 1Hosts | 2026-09-03 | 8/10 | 202,954 | Alternative baseline; published release has not changed since September—monitor maintenance |

---

# 📢 Ad Blocking Lists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| HaGeZi Ad-Shield | [link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/share/ad-shield-adblock.txt) | ads, tracking | Targets domains associated with Admiral/Ad-Shield ad-block recovery and publisher monetization infrastructure. | HaGeZi | Checked 2026-12-07 | 8/10 | 1,093 | Aggressive; can break websites using ad-block recovery; test with a dedicated Pi-hole group |
| RPiList EasyList Extended | [link](https://raw.githubusercontent.com/RPiList/specials/master/Blocklisten/easylist) | ads, tracking | DNS-adapted EasyList rules. | RPiList | Checked 2026-12-07 | 8/10 | 195,724 | DNS ABP rules counted from upstream; moderate aggressiveness |

---

# 🔞 Adult Content Blocking Lists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| OISD NSFW | [link](https://nsfw.oisd.nl) | adult | Adult site blocking list with low collateral damage. | OISD | Active 2026-12-07 | 9/10 | ~494,150 | Adult filtering; count from independently checked 2026-11-30 snapshot |

---

# 🪙 Cryptomining & Crypto Abuse Lists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| Prigent Crypto | [link](https://v.firebog.net/hosts/Prigent-Crypto.txt) | crypto | Dedicated crypto mining host list. | Prigent | 2026-10-19 | 8/10 | 11,490 | Mirrored by Firebog; source last published October 19 |

---

# 🦠 Malware Protection Lists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| RPiList Malware | [link](https://raw.githubusercontent.com/RPiList/specials/master/Blocklisten/malware) | malware | Regional malware tracking domains. | RPiList | Checked 2026-12-07 | 8/10 | 855,288 | DNS ABP domains counted directly; large list, optional extra protection |
| DandelionSprout Anti-Malware | [link](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/Alternate%20versions%20Anti-Malware%20List/AntiMalwareHosts.txt) | malware | Community maintained malware blocklist. | DandelionSprout | 2026-11-20 | 8/10 | 12,280 | Unique parsed hosts entries; source contains a few repeat hostnames |
| NoTrack Malware | [link](https://gitlab.com/quidsup/notrack-blocklists/raw/master/notrack-malware.txt) | malware | Malware domains used in the NoTrack project. | quidsup | 2026-09-07 | 7/10 | 125 | Small niche list; monitor for false positives |
| malware-filter URLhaus Hosts 🆕 | [link](https://malware-filter.gitlab.io/malware-filter/urlhaus-filter-hosts-online.txt) | malware | Current publicly accessible URLhaus-derived hostfile. | malware-filter (URLhaus data) | 2026-12-07 | 8/10 | 635 | Frequent updates; domains only in hosts format; avoids retired direct abuse.ch URL |

---

# 🧩 Mixed / Combined DNS Blocklists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| Hagezi Multi Pro | [link](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt) | ads, malware | Larger version of Multi Normal list. | HaGeZi | 2026-12-07 | 9/10 | 219,634 | HaGeZi recommended general-purpose tier; choose instead of Normal, not together |
| OISD Big | [link](https://big.oisd.nl) | ads, malware, phishing | Massive combined DNS blocklist. | OISD | Active 2026-12-07 | 9/10 | ~220,217 | Broader OISD superset; 2026-11-30 monitored snapshot, not exact live count |
| 1Hosts Xtra | [link](https://badmojr.github.io/1Hosts/Xtra/domains.txt) | ads, tracking, malware | Aggressive version of the 1Hosts blocklist for maximum filtering. | 1Hosts | 2026-09-03 | 8/10 | 1,116,940 | Aggressive beta; no new publish since September—monitor maintenance |
| Hagezi Ultimate | [link](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/ultimate.txt) | ads, malware, phishing | Most aggressive HaGeZi DNS blocklist. | HaGeZi | 2026-12-07 | 9/10 | 260,038 | Very aggressive; use only if breakage can be managed |

---

# 🎣 Phishing Protection Lists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| Phishing Army Extended | [link](https://phishing.army/download/phishing_army_blocklist_extended.txt) | phishing | Large continuously updated phishing list. | Phishing Army | 2026-12-06 | 9/10 | 146,626 | Generated frequently; current published domain-rule total |
| PhishDestroy Primary Active 🆕 | [link](https://cdn.jsdelivr.net/gh/phishdestroy/destroylist@main/rootlist/formats/primary_active/hosts.txt) | phishing, scam, malware | DNS-validated active phishing and scam hostnames. | PhishDestroy | 2026-12-06 | 8/10 | 140,432 | Newly catalogued, curated feed; newer maintainer with community/appeal process; overlaps with other phishing lists |
| CERT Polska Warning List 🆕 | [link](https://hole.cert.pl/domains/v2/domains.txt) | phishing, scam, malware | Active malicious-domain warning feed operated by Poland's national CERT. | CERT Polska (NASK) | Checked 2026-12-07 | **10/10** | 127,978 | National CERT warning list, especially useful for Polish-language threats; optional extra layer |

---

# ⚠️ Threat Intelligence & Suspicious Domains

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| Hagezi TIF | [link](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/tif.txt) | malware, phishing | Threat intelligence focused list. | HaGeZi | 2026-12-07 | 9/10 | 834,355 | Threat-focused add-on; source count is sharply lower than November and has been verified against latest upstream build |
| HaGeZi Fake 🆕 | [link](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/fake.txt) | scam, phishing | Fake shops, scam sites, rip-offs and subscription traps. | HaGeZi | 2026-12-07 | 9/10 | 10,501 | Specialized optional feed, mostly already covered by HaGeZi Multi/TIF |

---

# 📡 Telemetry & Privacy Blocklists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| HaGeZi Windows/Office Tracker | [link](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/native.winoffice.txt) | telemetry, tracking | Blocks Microsoft native telemetry and tracking endpoints built into devices, services, applications, and operating systems. | HaGeZi | 2026-12-04 | 9/10 | 406 | Test through separate Pi-hole groups; may affect Microsoft features |

---

# 📍 CNAME Cloaking & Tracking Lists

| Name | URL | Categories | Description | Maintainer | Updated | Rep | Entries | Notes |
|------|-----|------------|-------------|------------|---------|-----|---------|-------|
| Frogeye First-Party Trackers | [link](https://hostfiles.frogeye.fr/firstparty-trackers-hosts.txt) | tracking | Detects CNAME cloaked trackers. | Frogeye | 2026-12-06 | **10/10** | 15,159 | Generated daily; source-published output hostname count |

---

_This catalogue was reviewed on **December 7, 2026** for Pi-hole v6+ compatible list syntax, source maintenance and published counts. Most rules were counted directly from current upstream files. The two large OISD counts use 2026-11-30 independent healthcheck snapshots; those exact live feed totals could not be extracted in this review._  
_All 23 listed feeds represent approximately **5.17 million domains/rules before cross-list deduplication**, including the two approximate OISD counts. This is not a unique-domain total; Pi-hole gravity counts vary with overlap, format, upstream changes and filtering._
