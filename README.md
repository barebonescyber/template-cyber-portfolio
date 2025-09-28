# Template README Hub - Cyber on a Shoestring: Building Wagyu Career Skills on a Ramen Budget

> **Review me in 2 minutes:** Jump to **[Quick Links](#-quick-links)**, then open any project’s Proof (rule/report/policy/screenshot) and the Result summary.

---

## 🗺️ Navigation
- [Quick Links](#-quick-links)
- [Featured Projects (Top 5)](#-featured-projects-top-5)
- [Lanes & Artifacts](#-lanes--artifacts)
  - [Blue Team (Detection/Response)](#blue-team-detectionresponse)
  - [Red Team (Offense)](#red-team-offense)
  - [OSINT](#osint)
  - [GRC](#grc)
  - [CTI](#cti)
  - [Automation & Open Source](#automation--open-source)
- [Home Lab (Pantry‑Staple → Spice‑Rack Upgrades)](#-home-lab)
- [The 4P Loop + 6‑Week Cadence](#-the-4p-loop--6week-cadence)
- [Weekly Tasting Menu](#-weekly-tasting-menu)
- [Review Guide (One‑Specific‑Review)](#-review-guide-one-specific-review)
- [License](#-license)

---

## 🔗 Quick Links
- **Portfolio site:** _link_  
- **LinkedIn:** _link_ • **GitHub:** _link_ • **Blog:** _link_  
- **Resume (PDF):** _link_ • **One‑pager:** _link_  
- **Latest artifact:** _link_ (date)

---

## ⭐ Featured Projects (Top 5)
| Area | Title | Proof | Summary |
|---|---|---|---|
| Blue | Sigma: Suspicious `cmd.exe` Spawn (Win 4688) | [`rule.yml`](./blue/sigma/win_4688_cmd_spawn.yml) • [PCAP](./blue/examples/4688.pcap) | Detects cmd spawns with risky parents; validated on Security Onion |
| Red | Juice Shop: Broken Auth Report | [`report.pdf`](./red/reports/juice-shop-broken-auth.pdf) | Scope→Enum→Exploit→Fix; dev‑ready remediation |
| OSINT | Company Footprint One‑Pager | [`one-pager.md`](./osint/footprint_acme.md) | Domains, subdomains, infra pivots; citations & screenshots |
| GRC | Acceptable Use Policy + CSF Mapping | [`AUP.md`](./grc/policies/AUP.md) • [`mapping.csv`](./grc/mappings/csf_mapping.csv) | Policy + NIST CSF PR.AC alignment (via CISO Assistant) |
| Auto | Sigma Skeleton Generator | [`repo`](https://github.com/you/sigma-skeletoner) | Converts sample logs → Sigma scaffold; CLI + examples |

> Each project folder includes **Context → Steps → Proof → Result → Next**.

---

## 🧭 Lanes & Artifacts

### Blue Team (Detection/Response)
**Focus:** Detections, hunts, triage notes.  
**Stack:** Security Onion / ELK, Sigma.

- **Artifacts**
  - [`sigma/`](./blue/sigma/) — detection rules (YAML) + test logs/pcaps
  - [`hunts/`](./blue/hunts/) — hunt queries & results
  - [`playbooks/`](./blue/playbooks/) — triage/IR notes

**Sample Project**  
**Title:** Suspicious `cmd.exe` Spawn (Win 4688)  
**Proof:** [`rule.yml`](./blue/sigma/win_4688_cmd_spawn.yml) + [PCAP](./blue/examples/4688.pcap)  
**Result:** Alert fires on replay; low FP on baseline; coverage & gaps noted.

---

### Red Team (Offense)
**Focus:** Web vulns, AD privesc, reporting.  
**Stack:** Kali, Burp Suite, PortSwigger, BloodHound (optional).

- **Artifacts**
  - [`reports/`](./red/reports/) — client‑style PDFs/MD
  - [`notes/`](./red/notes/) — methodology & payloads
  - [`scripts/`](./red/scripts/) — helpers

**Sample Project**  
**Title:** Juice Shop Broken Auth  
**Proof:** [`report.pdf`](./red/reports/juice-shop-broken-auth.pdf)  
**Result:** Repro + exploit + prioritized remediation for devs.

---

### OSINT
**Focus:** Footprints, micro‑cases, CTFs with citations.  
**Stack:** Search ops, WHOIS/passive DNS, simple Python.

- **Artifacts**
  - [`cases/`](./osint/cases/) — one‑pagers (scope→pivots→proof)
  - [`data/`](./osint/data/) — small datasets & scripts
  - [`ctf/`](./osint/ctf/) — challenge write‑ups

**Sample Project**  
**Title:** Company Footprint (ACME)  
**Proof:** [`one-pager.md`](./osint/footprint_acme.md)  
**Result:** Mapped domains/subdomains; infra pivots; ethics boundaries noted.

---

### GRC
**Focus:** Policies, risk, control mappings & audits.  
**Stack:** CISO Assistant (Docker), NIST CSF/800‑53, ISO 27001.

- **Artifacts**
  - [`policies/`](./grc/policies/) — AUP, Password Policy, IR Plan
  - [`mappings/`](./grc/mappings/) — CSF/ISO control mapping tables
  - [`risk/`](./grc/risk/) — risk register entries

**Sample Project**  
**Title:** Acceptable Use Policy + CSF PR.AC mapping  
**Proof:** [`AUP.md`](./grc/policies/AUP.md) • [`mapping.csv`](./grc/mappings/csf_mapping.csv)  
**Result:** Control mapping + evidence plan + audit checklist.

---

### CTI
**Focus:** Technique analysis, IOCs, ATT&CK mapping.  
**Stack:** ATT&CK, OpenCTI/MISP (optional).

- **Artifacts**
  - [`techniques/`](./cti/techniques/) — TTP summaries (one‑pagers)
  - [`iocs/`](./cti/iocs/) — normalized CSVs/JSON
  - [`hunts/`](./cti/hunts/) — ATT&CK → hunt queries

**Sample Project**  
**Title:** T1059.x Script Execution Hunt  
**Proof:** [`hunt_query.ndjson`](./cti/hunts/t1059_hunt.ndjson)  
**Result:** Validated against lab data; mapped to ATT&CK; FP notes included.

---

### Automation & Open Source
**Focus:** Tiny tools, docs PRs, rule templaters.  
**Stack:** Python/PowerShell, Git.

- **Artifacts**
  - [`tools/`](./automation/tools/) — small CLIs (with examples)
  - [`prs/`](./automation/prs/) — merged pull requests (screens + links)
  - [`templates/`](./automation/templates/) — report/policy generators

**Sample Project**  
**Title:** Sigma Skeleton Generator  
**Proof:** [`repo`](https://github.com/you/sigma-skeletoner) + example input/output  
**Result:** Cut rule draft time from ~15m to ~3m; next: add ECS mappings.

---

## 🧪 Home Lab
**Pantry‑Staple MVP**  
Kali (attack) • Security Onion (detect) • DVWA/Juice Shop/Metasploitable (targets) • pfSense/OPNsense (segmentation)

**Good/Better/Best Cuts (hardware)**  
- **GOOD ($0–$150):** your current laptop/desktop + VirtualBox  
- **BETTER ($150–$300):** mini‑PC (8th–10th gen i5/i7 or Ryzen 5), 16 GB RAM, 512 GB SSD  
- **BEST VALUE ($300–$500):** refurb SFF/NUC or quiet workstation, 32 GB RAM, 1 TB SSD  
**Rule of thumb:** **RAM > CPU > Storage**; favor quiet/low‑power; keep cheap backups.

**Reference Stack & Topology**  
- **Hypervisor:** VirtualBox (single host) or Proxmox (spare box)  
- **Network:** NAT for updates + isolated LAB VLAN/segment for attacks  
- **VM sizing (guide):** Kali 2c/4GB/40GB; SO 4c/8–12GB/100GB; targets 1–2c/1–2GB  
- Snapshots per drill; track IPs/creds in KeePassXC; diagram in [`homelab/topology.png`](./homelab/topology.png)

**Spice‑Rack Upgrades**  
Containers (Docker) • SIEM (ELK/Splunk free) • Honeypots (T‑Pot/Cowrie/Canarytokens) • Cloud free tiers

---

## 🔄 The 4P Loop + 6‑Week Cadence
- **Prepare:** 1–2 links or one lesson; write a 5‑bullet plan (time‑box 60–90m).  
- **Practice:** run a scoped rep in your lab; capture evidence.  
- **Proof:** convert to artifact (rule/report/policy/video) with screenshots & metrics.  
- **Participate:** share value‑first; ask one specific review.

**Six‑Week Sprint**  
- **Weeks 1–4:** ship 3 artifacts in your lane.  
- **Week 5 (Automation/PR):** tiny script or small upstream pull request.  
- **Week 6 (Cross‑lane bridge):** translate one artifact into an adjacent lane (e.g., exploit → detection).

---

## 🍱 Weekly Tasting Menu
Pick one per week; consistency > intensity.

- **Red:** THM/HTB 5‑step write‑up (Scope → Enum → Vuln → Exploit → Fix)  
- **Blue:** 1 detection in SO/ELK + test logs/PCAP + alert logic  
- **OSINT:** 60‑min micro‑case → 1‑page report (scope → pivots → proof) + citations  
- **CTI/Cloud:** ATT&CK explainer or IAM misconfig demo (detect → remediate)

---

## 📨 Review Guide (One‑Specific‑Review)
**Ask small. Ask specific.**  
Example: “Could you tell me if my logsource and field names are right for this Sigma rule? Thank you!”

**Good ask examples:** logsource/fields OK? • remediation specific enough? • correct ATT&CK ID? • appropriate control mapping?

---

## 📄 License
Licensed under the **Apache License, Version 2.0**.  
You may not use this repository except in compliance with the License. You may obtain a copy at:

> https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an **“AS IS” BASIS**, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

**NOTICE (optional):** You can attribute as: “Portions © _Your Name_, _Year_. Template originally published at _repo URL_.”
