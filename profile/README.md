# Easy5GCore

Easy-to-run 4G/5G mobile core and IMS appliances: wizard-driven web UIs over
proven open-source network functions, for private LTE/5G networks with
VoLTE, VoNR and VoWiFi.

| Repository | What it is |
| --- | --- |
| [EasyIMS](https://github.com/Easy5GCore/EasyIMS) | IMS core appliance: P-/I-/S-CSCF (Kamailio), HSS integration, MMTel, SMS over IMS, MMS, voicemail, PSTN breakout, Wi-Fi calling, call trace. Go API + React UI. |
| [EasyOpen5GS](https://github.com/Easy5GCore/EasyOpen5GS) | Management appliance for the Open5GS 4G/5G packet core: setup wizard, L2 or L3 (OSPF/BGP) networking, subscribers, metrics, backups. |
| [EasyCore-gOpen5GS](https://github.com/Easy5GCore/EasyCore-gOpen5GS) | The packet core EasyOpen5GS builds: Globex5GS (an Open5GS 2.8 fork) plus the fixes VoLTE, VoNR and VoWiFi handovers need. `main` = Globex + our fixes, `globex-main` = Globex untouched. |
| [EasyCore-ePDG](https://github.com/Easy5GCore/EasyCore-ePDG) | ePDG for Wi-Fi calling: VectorCore ePDG plus our S2b and handover fixes. `main` = upstream + our fixes, `vectorcore-main` = upstream untouched. |
