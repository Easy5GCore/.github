# Easy5GCore

Easy-to-run 4G/5G mobile core and IMS appliances: wizard-driven web UIs over
proven open-source network functions, for private LTE/5G networks with
VoLTE, VoNR and VoWiFi. EasyCore deploys as one HA cluster: a core pair, an
IMS pair, an ePDG pair and an EasyDNS pair, owned by EasyManager. A single
host per product, still managed by EasyManager, is the small-site option.

**Start here:** [Deployment workflows](https://github.com/Easy5GCore/EasyManager/blob/main/docs/guides/deployment-workflows.md),
the order to deploy every setup, all by API.

## The Easy apps

The appliances you install and run, each with its own web UI and API.

| Repository | What it is |
| --- | --- |
| [EasyOpen5GS](https://github.com/Easy5GCore/EasyOpen5GS) | Management appliance for the 4G/5G packet core: setup wizard, L2 or L3 (OSPF/BGP) networking, subscribers, metrics, backups, HA pairs. It adopts the EasyDNS pair and feeds it its records; without EasyManager it is the hub of the cluster (owns EasyDNS, switches every pair). It builds and runs the core from EasyCore-gOpen5GS. |
| [EasyIMS](https://github.com/Easy5GCore/EasyIMS) | IMS core appliance: P-/I-/S-CSCF (Kamailio), HSS integration, MMTel, SMS over IMS, MMS, voicemail, PSTN breakout, Wi-Fi calling, call trace. Go API + React UI. It builds its own IMS components from source. |
| [EasyDNS](https://github.com/Easy5GCore/EasyDNS) | DNS appliance (BIND 9 inside): the cluster's telecom DNS (core, IMS and ePDG names), replacing the core's own BIND, on one server or as an active/standby pair. The core adopts it and feeds it the zones; EasyManager owns it when used. |
| [EasyManager](https://github.com/Easy5GCore/EasyManager) | The start point and one console for the whole cluster (vCenter for the Easy stack): one VM or an active/standby pair that adopts the cluster and owns every pair by API (core, IMS, EasyDNS, each ePDG node), with every product's pages inside it and Make Active everywhere. Optional: a cluster runs without it. Creating the VMs from EasyManager is still to come. |

## Deploy it with Claude

[Easy5GCore-Skill](https://github.com/Easy5GCore/Easy5GCore-Skill) is one Claude Code skill that deploys, controls
and configures the whole cluster by API, following the deployment workflows: say "Deploy Easy5GCore to Proxmox in L3
mode" and it asks only for what it cannot discover (hypervisor access, the service subnets, a /24 per product
recommended), shows the plan, deploys EasyManager first, then the cluster, and hands it to EasyManager.

## Shared modules and network functions

What the apps are built from. The shared modules are Go modules the apps
link in. The network functions are built from source on the hosts that run
them, at a tag or commit each app pins. EasyCore-MMTel is both: EasyIMS
links its packages, and each IMS host builds its daemon.

### Shared modules

| Repository | What it is |
| --- | --- |
| [EasyCore-HA](https://github.com/Easy5GCore/EasyCore-HA) | The shared high-availability module: the Go library every app (EasyManager included) links in for its active/standby pair, the owner-claim protocol EasyManager uses, and the controller binary of the ePDG pair (roles, floating addresses, health, file and image sync, signed switchover). |
| [EasyCore-MMTel](https://github.com/Easy5GCore/EasyCore-MMTel) | The MMTel packages EasyIMS links in: the XCAP and simservs document model, the call-decision engine, the services store and the operator's view of a subscriber's services. |

### Network functions

| Repository | What it is |
| --- | --- |
| [EasyCore-gOpen5GS](https://github.com/Easy5GCore/EasyCore-gOpen5GS) | The packet core EasyOpen5GS builds on each core host: Globex5GS (an Open5GS 2.8 fork) plus the fixes VoLTE, VoNR and VoWiFi handovers need. `main` = Globex + our fixes, `globex-main` = Globex untouched. |
| [EasyCore-ePDG](https://github.com/Easy5GCore/EasyCore-ePDG) | The ePDG for Wi-Fi calling, and the stack that runs it on each ePDG host (the ePDG and its 3GPP AAA). VectorCore ePDG plus our S2b and handover fixes. `main` = upstream + our fixes, `vectorcore-main` = upstream untouched. |
| [EasyCore-MMTel](https://github.com/Easy5GCore/EasyCore-MMTel) | The MMTel supplementary services server each IMS host builds (`easyims-mmtel`): Ut (XCAP) for phones (call forwarding, barring, identity restriction, call waiting), the call decisions of the telephony application server, voicemail notifications and the conference focus. EasyManager can upgrade or roll it back on its own. |

Untouched mirrors of the pinned upstream sources the builds fetch, so every
node builds from this org: [freeDiameter](https://github.com/Easy5GCore/freeDiameter)
and [prometheus-client-c](https://github.com/Easy5GCore/prometheus-client-c)
(the core), and [pyhss](https://github.com/Easy5GCore/pyhss) (EasyIMS). Each
pinned commit is tagged `easycore-pin-<commit>`.
