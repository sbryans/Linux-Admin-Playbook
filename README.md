<p align="center">
  <img src="assets/banner.svg" alt="Linux Administration Playbook" width="100%">
</p>

<p align="center">
  <b>A framework for running complex Linux estates — what to address, and when.</b><br>
  <sub>No scripts. No snippets. Just the decisions, the order, and the gates between them.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/scope-bare%20metal%20%7C%20VMs%20%7C%20containers-22D3EE?style=for-the-badge&labelColor=0B1020">
  <img src="https://img.shields.io/badge/MAC-SELinux%20%7C%20AppArmor-818CF8?style=for-the-badge&labelColor=0B1020">
  <img src="https://img.shields.io/badge/format-framework%2C%20not%20code-E879F9?style=for-the-badge&labelColor=0B1020">
</p>

---

## 📑 Contents

| # | Discipline | Core question | Jump |
|:-:|---|---|:-:|
| 0 | How to use this playbook | *Where do I start?* | [→](#0--how-to-use-this-playbook) |
| 1 | Observability & Topology | *What do we have — and what don't we?* | [→](#1--observability--topology) |
| 2 | Network Segmentation | *What can talk to what?* | [→](#2--network-segmentation--host-defence) |
| 3 | Templating & Baselines | *What does "good" look like on every node?* | [→](#3--templating--hardened-baselines) |
| ◆ | Mandatory Access Control | *What is each process allowed to touch?* | [→](#-cross-cutting-mandatory-access-control-selinux--apparmor) |
| 4 | XDR & SIEM Telemetry | *Would we notice?* | [→](#4--xdr--siem-telemetry) |
| 5 | Patching & Maintenance | *How do we stay current without breaking things?* | [→](#5--patching--maintenance-playbooks) |
| 6 | Disaster Recovery | *How fast can we come back — and to when?* | [→](#6--disaster-recovery-planning) |
| 7 | Incident Response | *What do we do when it's real?* | [→](#7--incident-response-planning) |
| 8 | Governance Response | *Who decides, who's told, what's proven?* | [→](#8--governance-response) |
| ∞ | Cadence, maturity & RACI | *How do we keep it running?* | [→](#-the-operating-rhythm) |

---

## 0 · How to use this playbook

<p align="center">
  <img src="assets/operating-loop.svg" alt="The Operating Loop" width="80%">
</p>

The eight disciplines are a **loop, not a checklist**. You walk them in order the first time (each one depends on the one before it). After that, they run concurrently, each at its own cadence. Lessons from **Respond** and **Govern** feed straight back into **Observe**.

> [!IMPORTANT]
> **Rule of the loop:** you can't secure what you haven't inventoried, segment what you haven't mapped, or detect what you haven't baselined. Don't skip ahead. A Falco ruleset on an unknown fleet is just noise.

```mermaid
flowchart LR
    classDef p1 fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef p2 fill:#4338CA,stroke:#818CF8,color:#fff
    classDef p3 fill:#A21CAF,stroke:#E879F9,color:#fff
    classDef p4 fill:#B45309,stroke:#FBBF24,color:#fff

    A["1 · Observe<br/>Inventory & topology"]:::p1 --> B["2 · Segment<br/>Flows & filtering"]:::p1
    B --> C["3 · Template<br/>Hardened baselines"]:::p2
    C --> M["◆ MAC<br/>SELinux / AppArmor"]:::p2
    M --> D["4 · Detect<br/>XDR & SIEM"]:::p2
    D --> E["5 · Patch<br/>& Maintain"]:::p3
    E --> F["6 · Recover<br/>DR"]:::p3
    F --> G["7 · Respond<br/>IR"]:::p3
    G --> H["8 · Govern<br/>Risk & reporting"]:::p4
    H -. "lessons learned" .-> A
```

### The three gates

Every discipline has an **exit gate**. Don't call a phase "done" until all three questions get a yes:

| Gate | Question |
|---|---|
| 🧾 **Documented** | Is it written down in the source of truth, not just in someone's head? |
| 🔁 **Repeatable** | Could a new team member do it from the runbook alone? |
| 📏 **Measured** | Is there a metric or alert that shows when it stops being true? |

---

## 1 · Observability & Topology

> **Core question:** *What do we have, what don't we have, and how does it all connect?*

### 🎯 Objective
Build **one source of truth** for every asset, network, relationship and owner. Then keep it honest by continuously comparing *what's declared* with *what's discovered*.

### ⏱ When
- **Day 0**, before anything else.
- **Continuously** after that: discovery runs on a schedule, and the reconciliation reports get reviewed every week.
- **On every change.** No change ticket closes until NetBox matches reality.

### 🧭 What to address

| Domain | Address | Notes |
|---|---|---|
| **Source of truth** | NetBox as the authoritative model: sites, racks, devices, VMs, clusters, prefixes, VLANs, VRFs, IPs, circuits | Model *intent*. Discovery tools model *reality*. Your job is the gap between them. |
| **Ownership** | Every asset has a business owner, a technical owner, a criticality tier and a data classification | No owner means no exceptions and no prod access |
| **Discovery** | Network scans, hypervisor APIs, cloud inventories, DHCP/DNS/ARP data, agent check-ins | Run several sources, because each one has blind spots |
| **OS & software inventory** | Distro, version, kernel, MAC mode, installed packages, listening services, local accounts | Feeds patching (§5) and vulnerability management |
| **Dependency mapping** | Service-to-service flows, shared storage, auth dependencies (LDAP/IdM/AD), DNS, NTP, PKI | Becomes the input for segmentation (§2) and DR ordering (§6) |
| **Observability stack** | Metrics, logs, traces, uptime checks, capacity trends | Ops health, kept separate from security telemetry (§4) but sharing collectors where you can |
| **Unknowns register** | Shadow IT, unmanaged hosts, orphaned VMs, end-of-life OS, undocumented flows | Treat the *unknowns* as your first risk register |

### 🔀 Reconciliation flow

```mermaid
flowchart TD
    classDef src fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef dec fill:#1E293B,stroke:#818CF8,color:#fff
    classDef bad fill:#7F1D1D,stroke:#F87171,color:#fff
    classDef ok fill:#14532D,stroke:#4ADE80,color:#fff

    N["NetBox<br/>declared intent"]:::src --> R{"Reconcile"}:::dec
    S["Discovery<br/>scans · APIs · agents"]:::src --> R
    R -->|"Match"| OK["✅ Healthy asset"]:::ok
    R -->|"In NetBox, not found"| G["👻 Ghost<br/>decommissioned? down?"]:::bad
    R -->|"Found, not in NetBox"| U["🕵️ Unknown<br/>shadow IT · rogue"]:::bad
    R -->|"Attributes differ"| D["⚠️ Drift<br/>IP · OS · owner"]:::bad
    G --> T["Ticket to owner<br/>SLA: 5 days"]
    U --> Q{"Owner found?"}:::dec
    Q -->|"Yes"| ON["Onboard → §3 baseline"]
    Q -->|"No"| IS["Isolate → §2 quarantine"]
    D --> T
```

### ✅ Exit criteria
- 100% of production assets have an owner and a criticality tier.
- Reconciliation runs on its own, and the delta is trending down.
- The dependency map covers every **Tier 0 / Tier 1** service.

### 🚫 Anti-patterns
- Spreadsheets as the source of truth.
- Discovery data imported straight into NetBox without review, so intent gets overwritten by reality.
- "We'll document it after the migration."

---

## 2 · Network Segmentation & Host Defence

> **Core question:** *What can talk to what, and what is it allowed to say?*

### 🎯 Objective
Turn the dependency map from §1 into an **explicit flow matrix** and enforce it in layers: the network edge, the host firewall and runtime behaviour. Default-deny everywhere you can.

### ⏱ When
- **After §1** gives you a trustworthy dependency map. Segmenting blind breaks production.
- **Rollout pattern:** observe → log-only → enforce, one zone at a time.
- **Every quarter:** review flows and expire stale rules.

### 🧭 What to address

| Layer | Address | Tooling family |
|---|---|---|
| **Zoning model** | Define zones by trust and function: Mgmt, Prod, Non-Prod, DMZ, Data, Backup, Security, Quarantine | VLANs / VRFs, cloud SGs, k8s network policies |
| **Flow matrix** | A source → destination → port → purpose → owner record for every allowed flow, kept in NetBox or alongside it | Becomes the firewall's source of truth |
| **Host firewall** | Default-deny inbound, explicit egress for sensitive tiers, rule sets generated from the matrix rather than hand-edited | **nftables** (preferred, replacing iptables), firewalld as a front-end on RHEL-family |
| **Admin plane** | SSH only from bastions/jump hosts, MFA, short-lived certificates, no direct root login | Bastion, SSH CA, PAM |
| **Brute-force & reputation** | Ban abusive sources on exposed services; share signals across the fleet | **fail2ban** (local), **CrowdSec** (collaborative) |
| **Runtime behaviour** | Detect unexpected process, file and network behaviour on hosts and containers | **Falco** (eBPF), auditd |
| **East-west** | Microsegmentation between workloads, mTLS between services | Cilium / Calico for k8s, service mesh, WireGuard overlays |
| **Egress control** | Proxy or allow-list outbound traffic; block direct internet from data and backup zones | Forward proxy, DNS filtering |
| **Quarantine zone** | A pre-built, isolated segment that any host can be moved into instantly | Used by §1 (unknowns) and §7 (containment) |

### 🔀 Zone model

```mermaid
flowchart LR
    classDef ext fill:#7F1D1D,stroke:#F87171,color:#fff
    classDef dmz fill:#B45309,stroke:#FBBF24,color:#fff
    classDef app fill:#4338CA,stroke:#818CF8,color:#fff
    classDef data fill:#6D28D9,stroke:#C4B5FD,color:#fff
    classDef mgmt fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef q fill:#111827,stroke:#F87171,color:#F87171,stroke-dasharray:5 5

    I(("Internet")):::ext --> W["DMZ<br/>WAF · reverse proxy"]:::dmz
    W --> A["App tier"]:::app
    A --> D["Data tier"]:::data
    D --> B["Backup vault<br/>pull-only"]:::data
    M["Mgmt / Bastion"]:::mgmt -.->|"SSH · MFA"| W
    M -.-> A
    M -.-> D
    S["Security zone<br/>SIEM · XDR"]:::mgmt
    W -.->|"logs"| S
    A -.->|"logs"| S
    D -.->|"logs"| S
    QZ["🚧 Quarantine<br/>no egress"]:::q
```

### 🔀 Rollout per zone

```mermaid
flowchart LR
    classDef s fill:#1E293B,stroke:#818CF8,color:#fff
    O["Observe flows<br/>2–4 weeks"]:::s --> L["Draft matrix<br/>owner sign-off"]:::s --> LO["Log-only rules<br/>alert on misses"]:::s --> E["Enforce<br/>default-deny"]:::s --> R["Review<br/>quarterly expiry"]:::s
    LO -->|"unexpected hits"| L
```

### ✅ Exit criteria
- Every allowed flow has an owner and a purpose.
- Host firewalls are default-deny inbound on 100% of production.
- Admin access is reachable *only* through the admin plane.
- Quarantine has been tested: a host can be isolated in minutes, not hours.

### 🚫 Anti-patterns
- "Allow any from internal."
- Hand-edited firewall rules that drift from the matrix.
- fail2ban treated as a firewall strategy. It's a speed bump, not a wall.

---

## 3 · Templating & Hardened Baselines

> **Core question:** *What does "good" look like, and how do we make every node start there and stay there?*

### 🎯 Objective
Every system (bare metal, VM, golden image, container base) is **born compliant** from a template and **kept compliant** through continuous checks. Choose the tool by how the fleet behaves, not by habit.

### ⏱ When
- **Before scale:** templates exist before the next batch of provisioning.
- **At build time:** images are scanned and remediated *before* they're published.
- **At runtime:** drift is detected continuously or on a schedule, depending on the model below.
- **On every new benchmark release:** re-baseline.

### 🧭 What to address

| Area | Address |
|---|---|
| **Benchmark selection** | Choose one reference profile per OS family (CIS, ANSSI BP-028, DISA STIG, or an internal derivative) and record your deliberate deviations |
| **Template catalogue** | Base OS images per distro and version, plus role layers (web, DB, k8s node, bastion). Versioned, signed and dated |
| **Build pipeline** | Image built → hardened → scanned → MAC verified enforcing → signed → published. Nothing manual |
| **Bare metal** | PXE / kickstart / preseed / autoinstall with the same baseline as VMs; firmware, BIOS/UEFI settings, Secure Boot, TPM |
| **Identity & secrets** | Central auth (IdM/LDAP/AD), no shared local accounts, secrets injected at runtime and never baked in |
| **Minimalism** | Remove unused packages, services, compilers and kernel modules; a smaller surface means fewer patches |
| **Integrity** | File integrity monitoring, signed packages only, verified repo mirrors |
| **Exceptions** | Every deviation from the benchmark goes in a register with an owner, a justification and an expiry date |

### ⚖️ OpenSCAP vs Rudder: choose by fleet profile

| Criterion | **OpenSCAP** | **Rudder** |
|---|---|---|
| Nature | Scanner and remediation generator against SCAP content | Continuous configuration management with a compliance view |
| Footprint on node | Light: runs at build time or on a schedule, then exits | Persistent agent with a small, steady overhead |
| Best for | Golden images, immutable or ephemeral nodes, audit evidence, constrained or high-load machines | Large, long-lived, mixed fleets where drift is the real enemy |
| Drift detection | Point-in-time (as fresh as the last scan) | Near-continuous, with automatic correction |
| Evidence | Standardised ARF/HTML reports, auditor-friendly | Dashboards, compliance history over time |
| Ops model | Pipeline-centric | Policy-centric, GUI plus API |

### 🔀 Decision tree

```mermaid
flowchart TD
    classDef dec fill:#1E293B,stroke:#818CF8,color:#fff
    classDef os fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef ru fill:#6D28D9,stroke:#C4B5FD,color:#fff
    classDef both fill:#A21CAF,stroke:#E879F9,color:#fff

    S(["New workload class"]) --> Q1{"Immutable or<br/>ephemeral?"}:::dec
    Q1 -->|"Yes"| A["OpenSCAP at build time<br/>rebuild instead of patching in place"]:::os
    Q1 -->|"No, long-lived"| Q2{"Node under<br/>sustained high load<br/>or resource-constrained?"}:::dec
    Q2 -->|"Yes"| B["OpenSCAP scheduled scans<br/>off-peak · agentless"]:::os
    Q2 -->|"No"| Q3{"Fleet size &<br/>change rate?"}:::dec
    Q3 -->|"Small · stable"| B
    Q3 -->|"Large · heterogeneous<br/>frequent drift"| C["Rudder continuous<br/>enforce + report"]:::ru
    C --> D["Hybrid: OpenSCAP for build<br/>& audit evidence,<br/>Rudder for runtime drift"]:::both
    A --> D
```

> [!TIP]
> The mature end state is usually **hybrid**. OpenSCAP stamps the image and produces the audit evidence; Rudder (or your config manager) keeps long-lived nodes from drifting. Same benchmark, two enforcement points.

### ✅ Exit criteria
- No production node was built outside the pipeline.
- Compliance score is published per template and per fleet, with a target (e.g. ≥ 95%).
- Exceptions register is current, and nothing in it is past its expiry date.

### 🚫 Anti-patterns
- "Golden image" last rebuilt 14 months ago.
- Hardening applied by hand after provisioning.
- Disabling SELinux or AppArmor in the template "to get it working" (see next section).

---

## ◆ Cross-cutting: Mandatory Access Control (SELinux / AppArmor)

<p align="center">
  <img src="assets/defense-layers.svg" alt="Defense in depth" width="80%">
</p>

> **Core question:** *If a service is compromised, what is it still allowed to do?*

MAC is the layer that holds **after** the attacker gets in. It isn't a phase you finish. It's a property every phase must preserve.

### 🧭 Strategy, not syntax

| Topic | What to decide |
|---|---|
| **Which framework** | Follow the distribution default. RHEL / Fedora / Alma / Rocky use **SELinux**; Debian / Ubuntu use **AppArmor**. Newer SUSE releases have moved to SELinux, so check per version. Don't swap a distro's MAC without a strong reason. |
| **Target state** | **Enforcing everywhere in production.** Permissive or complain mode is a *temporary, scoped* state with a ticket and an expiry date. |
| **Granularity** | Prefer per-domain or per-profile permissive over system-wide permissive. Never globally disable. |
| **Custom apps** | Every in-house service ships with its policy module or profile, owned by the app team and reviewed by security. |
| **Containers** | Container runtimes apply MAC labels or profiles by default. Keep them on, and document any privileged exceptions. |
| **Booleans & tunables** | Treat changed booleans or tunables as configuration: versioned, templated (§3), and checked for drift. |
| **Denials as telemetry** | AVC denials and AppArmor DENIED events go to the SIEM (§4). A spike in denials is either a broken deploy or an attacker. Both matter. |
| **Exceptions** | Every non-enforcing domain or profile goes in the §3 exceptions register. |

### 🔀 Adoption lifecycle

```mermaid
flowchart LR
    classDef s fill:#1E293B,stroke:#818CF8,color:#fff
    classDef e fill:#14532D,stroke:#4ADE80,color:#fff
    IN["Inventory<br/>current mode per host"]:::s --> LE["Learn<br/>permissive / complain<br/>scoped to one domain"]:::s
    LE --> TU["Tune<br/>review denials<br/>build targeted policy"]:::s
    TU -->|"new denials"| LE
    TU --> EN["Enforce<br/>monitor denials in SIEM"]:::e
    EN -->|"app change"| TU
```

### 🔀 When a denial fires

```mermaid
flowchart TD
    classDef dec fill:#1E293B,stroke:#818CF8,color:#fff
    classDef red fill:#7F1D1D,stroke:#F87171,color:#fff
    classDef grn fill:#14532D,stroke:#4ADE80,color:#fff

    D(["MAC denial in SIEM"]) --> Q1{"Linked to a<br/>recent change?"}:::dec
    Q1 -->|"Yes"| Q2{"Legitimate<br/>behaviour?"}:::dec
    Q2 -->|"Yes"| F["Fix label / policy / profile<br/>via template · never disable"]:::grn
    Q2 -->|"No"| IR["Treat as incident → §7"]:::red
    Q1 -->|"No"| Q3{"Unusual process,<br/>path or target?"}:::dec
    Q3 -->|"Yes"| IR
    Q3 -->|"No"| T["Tune alert<br/>document baseline"]:::grn
```

---

## 4 · XDR & SIEM Telemetry

> **Core question:** *If something bad happened on any node right now, would we notice, and could we prove what happened?*

### 🎯 Objective
Collect the **right** signals from every node, ship them reliably and tamper-evidently, correlate them centrally, and turn them into a small number of high-quality alerts with clear owners.

### ⏱ When
- **After §3:** you need a known baseline before "anomalous" means anything.
- **Sensor and agent rollout:** with the template, so every new node is born reporting.
- **Every month:** detection engineering review (new rules, tuning, coverage gaps).
- **After every incident:** add the detection that would have caught it sooner.

### 🧭 What to address

| Signal | Source on Linux | Why it matters |
|---|---|---|
| **Authentication** | sshd, PAM, sudo, IdM | Credential abuse, lateral movement |
| **Process execution** | auditd execve, EDR sensor, Falco | Living-off-the-land, droppers |
| **Privilege changes** | sudo, setuid, capabilities, group changes | Escalation |
| **MAC events** | SELinux AVC, AppArmor DENIED | Confinement violations (see ◆) |
| **File integrity** | FIM on /etc, binaries, keys, cron, systemd units | Persistence |
| **Network** | nftables drops/logs, Falco network rules, flow logs, DNS queries | C2, exfiltration, policy breaches |
| **Kernel & modules** | Module loads, eBPF program loads, kernel taint | Rootkits |
| **Package & config changes** | Package manager logs, config-management reports | Unauthorised change vs. approved change |
| **Container / k8s** | Runtime events, k8s audit log, admission decisions | Container escape, rogue workloads |
| **Ops health** | journald, service failures, disk/CPU anomalies | Often the first sign of crypto-mining or ransomware |

### 🔀 Telemetry pipeline

```mermaid
flowchart LR
    classDef node fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef pipe fill:#4338CA,stroke:#818CF8,color:#fff
    classDef core fill:#6D28D9,stroke:#C4B5FD,color:#fff
    classDef out fill:#A21CAF,stroke:#E879F9,color:#fff

    subgraph Node["🖥️ Every node"]
      direction TB
      J["journald / syslog"]:::node
      AU["auditd"]:::node
      FA["Falco"]:::node
      ED["XDR / EDR sensor"]:::node
      MAC["AVC / AppArmor"]:::node
    end
    Node --> C["Collector / forwarder<br/>buffer · TLS · enrich"]:::pipe
    C --> SIEM["SIEM<br/>normalise · correlate"]:::core
    ED --> XDR["XDR console<br/>endpoint response"]:::core
    XDR <--> SIEM
    SIEM --> AL["Alert triage<br/>SOC / on-call"]:::out
    SIEM --> ARC["Immutable archive<br/>retention policy"]:::out
    AL --> IR["§7 Incident Response"]:::out
```

### 🧭 Design principles
- **Time is evidence.** Every node is NTP/chrony-synced, and the SIEM alerts on clock drift.
- **Logs leave the box.** Forward them in near-real-time, so an attacker with root can't quietly erase history.
- **Agent health is a signal.** A node that stops reporting gets an alert, not silence.
- **Coverage map.** Map detections to MITRE ATT&CK for Linux so the gaps are visible.
- **Alert budget.** Every alert has an owner, a runbook and a target false-positive rate. Kill or tune what nobody acts on.
- **Retention** is set by regulatory and IR needs (§8), not by disk size.

### ✅ Exit criteria
- 100% of production nodes report; a missing heartbeat alerts within minutes.
- Detection coverage is mapped and reviewed every month.
- Every high-severity alert has a runbook linked to §7.

---

## 5 · Patching & Maintenance Playbooks

> **Core question:** *How do we stay current fast enough to matter, safely enough to sleep?*

### 🎯 Objective
Predictable, ring-based patching driven by **risk** (exploitability × exposure × criticality), plus a rhythm of hygiene tasks that stop slow rot.

### ⏱ When
| Trigger | Response window (example targets) |
|---|---|
| Actively exploited / KEV-listed, internet-facing | **Emergency:** 24–72 h |
| Critical CVSS, internal | **Expedited:** ≤ 7 days |
| High | Next monthly cycle |
| Medium / Low | Quarterly, or bundled with the next rebuild |
| Kernel | Live patch where supported, plus a reboot in the next window |

> Set your own targets in §8 and publish them. These numbers are a starting point, not a standard.

### 🔀 Patch rings

```mermaid
flowchart LR
    classDef r0 fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef r1 fill:#4338CA,stroke:#818CF8,color:#fff
    classDef r2 fill:#6D28D9,stroke:#C4B5FD,color:#fff
    classDef r3 fill:#A21CAF,stroke:#E879F9,color:#fff
    classDef gate fill:#1E293B,stroke:#FBBF24,color:#FCD34D

    SRC["Vendor advisories<br/>+ vuln scan results"] --> TRI{"Risk triage"}:::gate
    TRI --> R0["Ring 0 · Lab<br/>& golden image rebuild"]:::r0
    R0 --> G0{"Health OK?<br/>MAC denials normal?"}:::gate
    G0 --> R1["Ring 1 · Canary<br/>~5% prod, low criticality"]:::r1
    R1 --> G1{"24–48 h soak"}:::gate
    G1 --> R2["Ring 2 · Broad prod"]:::r2
    R2 --> G2{"SLOs stable?"}:::gate
    G2 --> R3["Ring 3 · Tier 0 / crown jewels<br/>dedicated window · CAB"]:::r3
    G0 -->|"Fail"| RB["Rollback · snapshot / previous image"]
    G1 -->|"Fail"| RB
    G2 -->|"Fail"| RB
```

### 🧭 What every patch run must address
1. **Pre-flight:** snapshot or backup confirmed (§6), change ticket, maintenance window, owner notified.
2. **Drain:** remove the node from the load balancer or cluster; check quorum for clustered services.
3. **Apply:** from internal, verified mirrors only.
4. **Reboot strategy:** decide whether a reboot is needed (kernel, glibc, systemd, OpenSSL) and don't leave "reboot pending" for weeks.
5. **Validate:** service health checks, MAC still enforcing, no new denials, agent reporting.
6. **Rejoin and record:** update inventory (§1) with the new versions; close the ticket with evidence.

### 🧰 Maintenance calendar

| Cadence | Task |
|---|---|
| **Daily** | Backup job status · agent heartbeat · disk/inode thresholds · failed services |
| **Weekly** | Reconciliation report (§1) · vulnerability scan delta · pending reboots · certificate expiry < 30 days |
| **Monthly** | Patch cycle · detection review (§4) · log rotation & retention check · stale account sweep |
| **Quarterly** | Firewall rule expiry review (§2) · access recertification · template rebuild · restore test (§6) · MAC exception review |
| **Yearly** | Benchmark re-baseline · DR full exercise · EOL roadmap (OS, kernel, hardware) · playbook rewrite |

### ✅ Exit criteria
- Patch latency per severity is measured and inside target.
- No production node is past the EOL date without a signed exception.
- Every patch run leaves evidence (before/after versions, health checks).

---

## 6 · Disaster Recovery Planning

> **Core question:** *When the site, cluster or data is gone, how fast do we come back, and to what point in time?*

### 🎯 Objective
Recovery targets agreed with the business, backed by backups that can be **proven to restore**, and recovery order driven by the dependency map from §1.

### ⏱ When
- **Business Impact Analysis (BIA):** first, before choosing any technology.
- **Restore tests:** at least quarterly per tier; Tier 0 more often.
- **Full DR exercise:** at least yearly, and after major architecture changes.

### 🧭 What to address

| Area | Address |
|---|---|
| **BIA & tiers** | Classify every service into a recovery tier with an agreed **RTO** (time to restore) and **RPO** (acceptable data loss) |
| **Backup strategy** | Follow **3-2-1-1-0**: 3 copies, 2 media, 1 off-site, 1 immutable/offline, 0 errors on verified restore |
| **Immutability** | Backup vault in its own zone (§2), pull-only, separate credentials and admin identities, WORM or object lock |
| **What to back up** | Data, plus *what you need to rebuild*: templates, the NetBox dump, secrets vault, PKI, IdM, config-management state, DNS zones, runbooks |
| **Recovery order** | Derive it from dependencies: identity → DNS/NTP → PKI → network → data → apps → front-ends |
| **Rebuild vs restore** | For templated nodes, *rebuilding* from §3 is often faster and cleaner than restoring an image |
| **Runbooks** | Step-by-step, readable offline (on paper or a separate system), with contacts that still work if email is down |
| **Testing** | Tabletop → component restore → service failover → full site failover |

### 🔀 Recovery sequencing

```mermaid
flowchart TD
    classDef t0 fill:#7F1D1D,stroke:#F87171,color:#fff
    classDef t1 fill:#B45309,stroke:#FBBF24,color:#fff
    classDef t2 fill:#4338CA,stroke:#818CF8,color:#fff
    classDef t3 fill:#0E7490,stroke:#22D3EE,color:#fff

    E(["🔥 Disaster declared"]) --> V["Verify backup integrity<br/>& that it's clean (not encrypted / backdoored)"]:::t0
    V --> ID["Tier 0 · Identity, DNS, NTP, PKI"]:::t0
    ID --> NET["Tier 0 · Network core & firewalls"]:::t0
    NET --> SEC["Tier 0 · SIEM / XDR so you can see"]:::t0
    SEC --> DATA["Tier 1 · Databases & storage"]:::t1
    DATA --> APP["Tier 1 · Core applications"]:::t1
    APP --> T2["Tier 2 · Business services"]:::t2
    T2 --> T3["Tier 3 · Internal tooling & non-prod"]:::t3
    T3 --> PIR["Post-recovery review → §8"]
```

> [!WARNING]
> In a ransomware scenario, **DR and IR merge**. Never restore into an environment that hasn't been declared clean by §7. Recovering onto a compromised identity plane just hands the keys back.

### ✅ Exit criteria
- Every service has a tier, an RTO and an RPO signed off by its business owner.
- The last restore test per tier is recent and *passed* inside RTO.
- At least one backup copy is immutable and reachable without production credentials.

---

## 7 · Incident Response Planning

> **Core question:** *When it's real, does everyone know their role, their authority and their first ten moves?*

### 🎯 Objective
A rehearsed, role-based response that contains fast, keeps the evidence, eradicates completely and feeds lessons back into the loop. Align it to NIST SP 800-61 / CSF 2.0 or ISO/IEC 27035.

### ⏱ When
- **Before you need it:** roles, contacts, authority and tooling pre-agreed.
- **Tabletops:** quarterly, with rotating scenarios (ransomware, insider, supply chain, leaked credentials, cloud key compromise).
- **Live:** the moment an alert crosses the declared-incident threshold.

### 🔀 IR lifecycle

```mermaid
flowchart LR
    classDef p fill:#1E293B,stroke:#818CF8,color:#fff
    classDef hot fill:#7F1D1D,stroke:#F87171,color:#fff
    classDef cool fill:#14532D,stroke:#4ADE80,color:#fff

    P["Prepare"]:::p --> D["Detect &<br/>Triage"]:::p --> A["Analyse &<br/>Scope"]:::hot --> C["Contain"]:::hot --> E["Eradicate"]:::hot --> R["Recover"]:::cool --> L["Lessons<br/>learned"]:::cool
    L -.-> P
    A <-.-> C
```

### 🧭 Linux-specific decisions to pre-agree

| Decision | Guidance |
|---|---|
| **Evidence before action** | Capture volatile data (memory, running processes, network connections, loaded modules) *before* rebooting or patching. Order of volatility matters. |
| **Don't "fix" the crime scene** | Don't relabel the filesystem, reinstall packages or clear logs before evidence is preserved. |
| **Containment options** | Ranked from least to most disruptive: tighten host firewall → move to quarantine zone (§2) → XDR network isolation → suspend VM / snapshot → power off. Know in advance who can authorise each one. |
| **Credential hygiene** | Assume any secret on the host is burned: SSH keys, service accounts, API tokens, kube configs. Pre-plan bulk rotation. |
| **Eradicate by rebuild** | Rebuild from a trusted template (§3) instead of cleaning in place, unless forensics says otherwise. |
| **Scope with telemetry** | Use the SIEM (§4) and the dependency map (§1) to find lateral movement before declaring containment. |
| **Out-of-band comms** | A war-room channel that doesn't depend on possibly compromised infrastructure. |

### 🔀 Severity & escalation

```mermaid
flowchart TD
    classDef dec fill:#1E293B,stroke:#818CF8,color:#fff
    classDef s1 fill:#7F1D1D,stroke:#F87171,color:#fff
    classDef s2 fill:#B45309,stroke:#FBBF24,color:#fff
    classDef s3 fill:#4338CA,stroke:#818CF8,color:#fff
    classDef s4 fill:#0E7490,stroke:#22D3EE,color:#fff

    AL(["Alert / report"]) --> Q1{"Confirmed<br/>malicious?"}:::dec
    Q1 -->|"No"| S4["SEV4 · tune / close"]:::s4
    Q1 -->|"Yes"| Q2{"Tier 0/1 asset<br/>or regulated data?"}:::dec
    Q2 -->|"No"| Q3{"Spreading?"}:::dec
    Q3 -->|"No"| S3["SEV3 · team-level response"]:::s3
    Q3 -->|"Yes"| S2
    Q2 -->|"Yes"| Q4{"Data exfiltrated,<br/>service down or<br/>ransomware?"}:::dec
    Q4 -->|"No"| S2["SEV2 · IR lead + management"]:::s2
    Q4 -->|"Yes"| S1["SEV1 · Crisis cell<br/>exec · legal · comms → §8"]:::s1
```

### 👥 Core roles
**Incident Commander** (decides) · **Technical Lead** (directs analysis) · **Scribe** (timeline and evidence log) · **Comms Lead** (internal and external messages) · **Liaison** (legal, DPO, regulators, insurer, law enforcement) · **Service Owners** (on call when their service is touched).

### ✅ Exit criteria
- Every role has a named primary and backup, with contacts held off-platform.
- The last tabletop is less than a quarter old, and its action items are tracked to closure.
- Mean time to contain is measured and improving.

---

## 8 · Governance Response

> **Core question:** *Who owns the risk, who must be told, by when, and can we prove we did what we said?*

### 🎯 Objective
Wrap the technical loop in accountability: policies that match reality, risk decisions taken by the right people, regulatory clocks met, and evidence that stands up to an auditor.

### ⏱ When
- **Continuously:** risk register and exceptions maintained.
- **On incident:** regulatory and contractual notification clocks start at *awareness*, not at confirmation.
- **Every quarter:** risk committee or steering review.
- **Every year:** policy review, external audit, playbook revision.

### 🧭 What to address

| Area | Address |
|---|---|
| **Policy stack** | Policy (why) → Standard (what) → Procedure / Playbook (how), with this document sitting at the procedure layer |
| **Risk register** | Every gap found in §1–§7 becomes a risk with an owner, a rating, a treatment and a due date |
| **Exceptions** | Single register (benchmark deviations, MAC permissive domains, firewall exceptions, EOL systems), each with an expiry date |
| **Regulatory mapping** | Map controls to the frameworks you're subject to: e.g. **ISO 27001**, **NIS2**, **DORA** (financial sector), **GDPR**, **PCI DSS**, **SOC 2** |
| **Notification clocks** | Pre-write decision trees and templates. Examples: GDPR personal-data breach to the supervisory authority within 72 h; NIS2 early warning within 24 h, then notification at 72 h and a final report within a month; DORA major ICT incidents follow its own staged reporting timelines. *Always confirm against the current texts and your legal counsel.* |
| **Third parties** | Supplier and MSP security obligations, right to audit, incident-notification clauses, exit plans |
| **Evidence** | Automated collection: compliance scans (§3), patch latency (§5), restore tests (§6), tabletop reports (§7) |
| **Metrics & reporting** | A small set of KPIs/KRIs reported upward every quarter (see below) |

### 🔀 Incident-to-governance flow

```mermaid
flowchart TD
    classDef dec fill:#1E293B,stroke:#818CF8,color:#fff
    classDef act fill:#B45309,stroke:#FBBF24,color:#fff
    classDef ext fill:#7F1D1D,stroke:#F87171,color:#fff

    I(["SEV1 / SEV2 from §7"]) --> CL["Start the clocks<br/>timestamp awareness"]:::act
    CL --> Q1{"Personal data<br/>involved?"}:::dec
    Q1 -->|"Yes"| DPO["DPO assessment<br/>→ supervisory authority<br/>→ data subjects if high risk"]:::ext
    Q1 --> Q2{"In scope of<br/>NIS2 / DORA /<br/>sector rules?"}:::dec
    Q2 -->|"Yes"| REG["Regulator / CSIRT<br/>staged reports"]:::ext
    Q2 --> Q3{"Contractual<br/>obligations?"}:::dec
    Q3 -->|"Yes"| CUS["Customers · partners · insurer"]:::ext
    DPO --> REC["Record decisions<br/>& rationale"]:::act
    REG --> REC
    CUS --> REC
    REC --> PIR["Post-incident review<br/>→ risk register → §1"]:::act
```

### 📊 Suggested KPIs / KRIs

| Metric | Fed by |
|---|---|
| % assets with owner & tier | §1 |
| Unknown / unmanaged asset count | §1 |
| % prod with default-deny host firewall | §2 |
| Baseline compliance score per fleet | §3 |
| % nodes with MAC enforcing | ◆ |
| Telemetry coverage & agent health | §4 |
| Mean time to detect / contain | §4 · §7 |
| Patch latency by severity vs. target | §5 |
| Restore test pass rate inside RTO | §6 |
| Open exceptions past expiry | §8 |

### ✅ Exit criteria
- Every control in scope maps to an owner and an evidence source.
- Notification decision trees and templates are pre-approved by legal.
- The board or management receives the KPI pack every quarter.

---

## 🔄 The Operating Rhythm

### Phase-in roadmap

```mermaid
gantt
    title First-year rollout (indicative)
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Foundation
    1 · Inventory & NetBox          :a1, 2027-01-04, 45d
    2 · Flow mapping & zoning       :a2, after a1, 45d
    section Hardening
    3 · Templates & pipeline        :a3, 2027-02-15, 60d
    ◆ · MAC to enforcing            :a4, after a3, 60d
    section Detection
    4 · Telemetry & SIEM            :a5, 2027-03-15, 75d
    5 · Patch rings live            :a6, 2027-04-01, 45d
    section Resilience
    6 · BIA, backups, restore tests :a7, 2027-05-01, 60d
    7 · IR plan & first tabletop    :a8, 2027-06-01, 30d
    8 · Governance pack & KPIs      :a9, 2027-06-15, 45d
```

### 📈 Maturity model

| Level | Name | What it looks like |
|:-:|---|---|
| 1 | **Reactive** | Spreadsheets, hand-built servers, MAC disabled, patching when something breaks |
| 2 | **Defined** | NetBox exists, templates exist, MAC permissive, a SIEM exists but nobody watches it |
| 3 | **Managed** | Reconciliation automated, default-deny firewalls, MAC enforcing, patch rings, quarterly restore tests |
| 4 | **Measured** | KPIs reported, detections mapped to ATT&CK, exceptions expire automatically, tabletops every quarter |
| 5 | **Adaptive** | Every incident and drill changes the templates, detections and policies within one cycle |

### 👥 RACI

| Discipline | Sysadmin / SRE | Network | Security / SOC | App owners | CISO / Mgmt | Legal / DPO |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 · Observe | **R** | R | C | C | A | – |
| 2 · Segment | R | **R** | C | C | A | – |
| 3 · Template | **R** | – | C | C | A | – |
| ◆ · MAC | R | – | **R** | C | A | – |
| 4 · Detect | C | C | **R** | I | A | – |
| 5 · Patch | **R** | R | C | C | A | – |
| 6 · Recover | **R** | R | C | **R** | A | I |
| 7 · Respond | R | R | **R** | C | A | C |
| 8 · Govern | C | C | R | C | **A/R** | **R** |

<sub>R = Responsible · A = Accountable · C = Consulted · I = Informed</sub>

---

## 📚 Glossary

| Term | Meaning |
|---|---|
| **MAC** | Mandatory Access Control: kernel-enforced policy that confines processes regardless of user permissions (SELinux, AppArmor) |
| **AVC** | Access Vector Cache: the SELinux component that logs denials |
| **SCAP** | Security Content Automation Protocol: the standard for machine-readable benchmarks, used by OpenSCAP |
| **RTO / RPO** | Recovery Time Objective / Recovery Point Objective |
| **KEV** | Known Exploited Vulnerabilities: catalogues of CVEs seen exploited in the wild |
| **XDR** | Extended Detection & Response: endpoint plus network plus identity telemetry with response actions |
| **Drift** | Any difference between declared state and actual state |

---

<p align="center">
  <sub>Framework, not firmware. Adapt the targets, keep the order, never skip the gates.</sub><br>
  <sub>🐧 Built for operators who'd rather prevent the incident than write the post-mortem.</sub>
</p>
