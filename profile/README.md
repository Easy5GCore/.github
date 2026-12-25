# Easy5GCore

Easy-to-run 4G/5G mobile core and IMS appliances: wizard-driven web UIs over
proven open-source network functions, for private LTE/5G networks with
VoLTE, VoNR and VoWiFi. EasyCore deploys as one HA cluster: a core pair, an
IMS pair, an ePDG pair and an EasyDNS pair.

## The Easy apps

The appliances you install and run, each with its own web UI and API.

| Repository | What it is |
| --- | --- |
| [EasyOpen5GS](https://github.com/Easy5GCore/EasyOpen5GS) | Management appliance for the 4G/5G packet core: setup wizard, L2 or L3 (OSPF/BGP) networking, subscribers, metrics, backups, HA pairs. The hub of the cluster: it drives the EasyDNS pair and can switch every pair. It builds and runs the core from EasyCore-gOpen5GS. |
| [EasyIMS](https://github.com/Easy5GCore/EasyIMS) | IMS core appliance: P-/I-/S-CSCF (Kamailio), HSS integration, MMTel, SMS over IMS, MMS, voicemail, PSTN breakout, Wi-Fi calling, call trace. Go API + React UI. It builds its own IMS components from source. |
| [EasyDNS](https://github.com/Easy5GCore/EasyDNS) | BIND 9 DNS appliance: the cluster's telecom DNS (core, IMS and ePDG names) on one server or as an active/standby pair. EasyOpen5GS and EasyIMS publish their zones to it. |
| [EasyManager](https://github.com/Easy5GCore/EasyManager) | One place to deploy, configure and control the whole cluster (vCenter for the Easy stack): a single VM that adopts or deploys a cluster and owns it. Optional: a cluster deployed by hand runs without it. Early: read-only adoption and the live cluster view today. |

## Deploy it with Claude

[Easy5GCore-Skill](https://github.com/Easy5GCore/Easy5GCore-Skill) is one Claude Code skill that deploys, controls
and configures the whole cluster: say "Deploy Easy5GCore to Proxmox in L3 mode" and it asks only for what it cannot
discover (hypervisor access, management network, router peering, service subnets, PLMN), shows the plan, then runs it.

## The shared module and the network functions

What the apps are built from. EasyCore-HA is the high-availability module
every app links in. The two forks are upstream projects with our fixes
applied, built from source: the core by EasyOpen5GS on each core host, the
ePDG stack on each ePDG host.

| Repository | What it is |
| --- | --- |
| [EasyCore-gOpen5GS](https://github.com/Easy5GCore/EasyCore-gOpen5GS) | The packet core EasyOpen5GS builds: Globex5GS (an Open5GS 2.8 fork) plus the fixes VoLTE, VoNR and VoWiFi handovers need. `main` = Globex + our fixes, `globex-main` = Globex untouched. |
| [EasyCore-ePDG](https://github.com/Easy5GCore/EasyCore-ePDG) | The ePDG for Wi-Fi calling, and the stack that runs it (the ePDG and its 3GPP AAA). VectorCore ePDG plus our S2b and handover fixes. `main` = upstream + our fixes, `vectorcore-main` = upstream untouched. |
| [EasyCore-HA](https://github.com/Easy5GCore/EasyCore-HA) | The shared high-availability module: the Go library every app links in for its active/standby pair, and the controller binary of the ePDG pair (roles, floating addresses, health, file and image sync, signed switchover). |

Untouched mirrors of the pinned upstream sources the builds fetch, so every
node builds from this org: [freeDiameter](https://github.com/Easy5GCore/freeDiameter)
and [prometheus-client-c](https://github.com/Easy5GCore/prometheus-client-c)
(the core), and [pyhss](https://github.com/Easy5GCore/pyhss) (EasyIMS). Each
pinned commit is tagged `easycore-pin-<commit>`.
