# Home Lab

A self-managed home network and private cloud, built in stages: **network first, then storage, then services.** This README is a living document. It records the current state of the lab, the reasons behind each decision, and what comes next.

> **Last updated:** 2026-12-01 · **State reflects:** 2026-11-23
> **Status:** 🟢 OPNsense firewall live · 🟡 VLAN segmentation next · ⚪ NAS and Proxmox host planned

---

## Contents

1. [Goals](#goals)
2. [Constraints](#constraints)
3. [Current topology](#current-topology)
4. [Hardware inventory](#hardware-inventory)
5. [Network and addressing](#network-and-addressing)
6. [Services](#services)
7. [Decision log](#decision-log)
8. [Setup notes](#setup-notes)
9. [Incidents and known issues](#incidents-and-known-issues)
10. [Roadmap](#roadmap)
11. [Lessons learned](#lessons-learned)
12. [Changelog](#changelog)

---

## Goals

- Run a **fully self-managed network**: my own firewall, my own segmentation, no ISP-controlled routing.
- Host my own services: **Immich** (photos), **Jellyfin** (my physical media, streamed to family and friends), network-wide DNS filtering, and eventually a personal portfolio site.
- Build a **SOC lab**: an always-on **Splunk** SIEM that collects firewall and lab logs, with attacker/victim VMs I can spin up on demand.
- Document every decision so the lab doubles as a portfolio piece.

## Constraints

| Constraint | Impact on design |
|---|---|
| Xfinity internet with the ISP gateway as the only modem | The gateway must run in bridge mode so my own firewall gets the public IP and I avoid double NAT. |
| All hardware lives in the living room by the coax line, and it must be hidden. No visible Ethernet runs. | Small form factor everywhere: mini PCs, a compact rack, a compact NAS case. |
| Budget: about $150–200 per mini PC; about $600 for the NAS build (not counting case and drives) | Used enterprise mini PCs (Dell OptiPlex Micro, Lenovo ThinkCentre Tiny) over new hardware. |
| A move is coming | No permanent cabling. Everything should be easy to pack up and redeploy. |
| Household load: 3 computers, 3 game consoles, smart TVs, a video doorbell, smart-home devices, a pet camera, and a work-from-home user | Reliability matters. Changes are staged and tested before cutover, with time to settle between steps. |

---

## Current topology

```mermaid
flowchart TD
    ISP(["Internet (Xfinity)"]) --> GW["Xfinity gateway<br/>bridge mode, modem only"]
    GW -->|"WAN · public IP"| FW["OPNsense firewall<br/>Dell OptiPlex 3050 Micro<br/>192.168.50.1"]
    FW -->|"LAN"| LAN

    subgraph LAN["LAN · 192.168.50.0/24 (management and servers)"]
        SW["Netgear GS108Ev4<br/>8-port managed switch<br/>192.168.50.9"]
        AP["ASUS ZenWiFi BQ16 Pro<br/>access point mode<br/>192.168.50.2"]
        NAS["TrueNAS SCALE (laptop)<br/>192.168.50.10<br/>Immich · Nginx + SSL"]
    end

    AP -.->|"Wi-Fi"| CLIENTS["Wi-Fi clients<br/>computers, consoles, TVs,<br/>work laptop, IoT devices"]
    PC["Gaming PC<br/>on-demand lab VMs"] -.->|"not wired to the switch"| AP
```

**Traffic path:** Internet → Xfinity gateway (bridged) → OPNsense (routing, firewall, DHCP, NAT) → LAN → switch, access point and servers.

> Every device is currently on one flat LAN. The ASUS default/IoT Wi-Fi split was set up before the cutover; VLANs on OPNsense and the managed switch will replace it (see [Roadmap](#roadmap)).

---

## Hardware inventory

### In service

| Device | Specs | Role | Notes |
|---|---|---|---|
| Xfinity gateway | ISP-provided | Modem | Bridge mode |
| **Dell OptiPlex 3050 Micro** | i5-6500T, 8 GB RAM, 128 GB SATA SSD | **OPNsense firewall** | Bought used for $87 + shipping. Wi-Fi card removed; Intel i226-V 2.5GbE added via M.2 A+E. Interfaces: `igc0` (Intel i226-V), `re0` (onboard Realtek). |
| ASUS ZenWiFi BQ16 Pro | Quad-band Wi-Fi 7, 2× 10G ports | Wireless access point | Was the main router until the OPNsense cutover |
| Netgear GS108Ev4 | 8-port "Plus" managed switch | LAN switching, future VLAN trunking | Sits in the rack setup |
| Laptop running TrueNAS SCALE | — | Storage and apps | One pool: `ImmichPool`. To be replaced by a dedicated NAS. |
| Gaming PC | i9-12900KF, RTX 3080, Z690 | Gaming + on-demand lab VMs | Not a server; VMs run only when needed |

### Planned

| Device | Role | Status |
|---|---|---|
| Mini PC #2 (OptiPlex Micro or Lenovo ThinkCentre M720q class) | Proxmox VE host: always-on Splunk and other VMs | Not purchased |
| DIY NAS: Jonsbo N4 case + ASRock B760M Pro-A D4 | TrueNAS SCALE storage + Jellyfin | Parts selected (see [ADR-011](#adr-011-diy-truenas-nas-over-a-prebuilt-nas)) |
| Compact 10-inch rack | Holds the switch and mini PCs; spare bays could hold NAS drives | Under consideration |

---

## Network and addressing

| Item | Value |
|---|---|
| LAN subnet | `192.168.50.0/24` |
| Static reservations | `.0`–`.13` |
| OPNsense LAN | `192.168.50.1` |
| ASUS access point | `192.168.50.2` |
| Managed switch | `192.168.50.9` |
| TrueNAS | `192.168.50.10` |
| DHCP | Served by OPNsense |
| Firewall WAN | Public IP from the bridged Xfinity gateway |

### Planned VLAN layout

| Network | Purpose | Notes |
|---|---|---|
| `192.168.50.0/24` (existing LAN) | Management and servers | Kept as-is so TrueNAS and the switch don't need new IPs |
| Trusted VLAN | Personal computers, phones, work laptop | New subnet |
| IoT VLAN | Doorbell, pet camera, smart-home devices, TVs | New subnet; no access to trusted or management |
| Guest VLAN | Visitors | Internet only |

No lab VLAN for now: lab VMs run on the gaming PC, which isn't wired to the switch.

---

## Services

| Service | Host | Status | Notes |
|---|---|---|---|
| OPNsense (firewall, routing, DHCP, NAT) | OptiPlex 3050 Micro | ✅ Live | SSH enabled, key-only |
| Immich (photo library) | TrueNAS laptop | 🔄 Fresh rebuild | Old data couldn't be recovered; re-uploading from iPhone |
| Nginx reverse proxy + SSL | TrueNAS laptop | ✅ Working | |
| Cloudflare Tunnel | — | ⚪ Planned | Remote access to Immich without opening ports |
| AdGuard Home | — | ⚪ Planned | Network-wide DNS filtering |
| Splunk SIEM | Proxmox host | ⚪ Planned | Waiting on the Proxmox hardware |
| Jellyfin | DIY NAS | ⚪ Planned | Physical media library, remote streaming for family and friends |
| Portfolio website | — | ⚪ Planned | Self-hosted |

---

## Decision log

Each entry records a decision, why I made it, and what I rejected. New decisions go at the bottom.

### ADR-001: Network first, services later
- **Decision:** Build a solid network foundation before adding storage or services.
- **Why:** Every later service depends on routing, DNS and segmentation. Complexity should be earned, not assumed up front.

### ADR-002: ASUS ZenWiFi BQ16 Pro as the wireless platform
- **Decision:** Buy a single BQ16 Pro.
- **Why:** Quad-band Wi-Fi 7, two 10G ports, a built-in VPN server, USB WAN (phone tethering as ISP backup), and custom DNS.
- **Alternatives considered:** A single-node ZenWiFi Pro 7 mesh. Buying a mesh system to run one node means paying for mesh capability I wouldn't use.

### ADR-003: Put the Xfinity gateway in bridge mode
- **Decision:** Bridge the ISP gateway so my own router gets the public IP.
- **Why:** Avoids double NAT, which breaks port forwarding and complicates VPN and remote access.
- **Alternatives considered:** DMZ on the gateway (still two NAT layers); leaving the ASUS behind the gateway in AP mode (gives up control).

### ADR-004: Cloudflare Tunnel for remote access to Immich
- **Decision:** Expose Immich through a Cloudflare Tunnel instead of port forwarding.
- **Why:** Earlier attempts ran into Xfinity gateway limitations and port conflicts. An outbound-only tunnel opens no inbound ports, which also shrinks the attack surface.

### ADR-005: Rebuild Immich from scratch
- **Decision:** Start a fresh Immich instance and re-upload from my iPhone.
- **Why:** The old data wasn't recoverable: `ImmichPool` showed no expandable child datasets, and the old database password was lost.
- **Lesson:** Store credentials in a password manager and back up the app database separately from the media.

### ADR-006: Don't run Splunk on TrueNAS
- **Decision:** Run Splunk on a dedicated Proxmox host instead of TrueNAS.
- **Why:** Tried it as a TrueNAS Docker app, then as a TrueNAS VM (100 GiB zvol on `ImmichPool`). A SIEM needs dedicated, always-on compute, and it shouldn't compete with the storage box.

### ADR-007: A dedicated firewall appliance
- **Decision:** Run OPNsense bare-metal on its own mini PC, separate from the virtualization host.
- **Why:** Rebooting or breaking the VM host shouldn't take the internet down for the household. It also keeps a clean security boundary.
- **Alternatives considered:** OPNsense as a VM on Proxmox: fewer boxes, but the whole network would depend on the hypervisor.

### ADR-008: Dell OptiPlex 3050 Micro + Intel i226-V adapter as the firewall
- **Decision:** Use a used 3050 Micro ($87), remove the Wi-Fi card, and put an Intel i226-V 2.5GbE adapter in the M.2 A+E slot for a second NIC.
- **Why:** It's cheap, quiet and small enough to hide, and the Intel NIC is well supported by OPNsense (`igc` driver).
- **Context:** I lost an auction for a 3050 Micro that already had a built-in i226 port, so I added the NIC myself.

### ADR-009: Stage the OPNsense cutover
- **Decision:** Test OPNsense behind the ASUS first, then cut over with the ASUS moving to AP mode at `192.168.50.2`.
- **Why:** The household depends on the network, including a work-from-home user. Testing first keeps the risk and the downtime low.

### ADR-010: Keep the existing subnet as management; new VLANs for everything else
- **Decision:** Keep `192.168.50.0/24` for management and servers; create trusted, IoT and guest VLANs.
- **Why:** TrueNAS and the switch keep their addresses, so nothing on the server side has to be re-addressed. IoT devices are the least trustworthy devices in the house and should be isolated from everything else.
- **Not doing (yet):** A lab VLAN. Lab VMs live on the gaming PC, which isn't on the switch.

### ADR-011: DIY TrueNAS NAS over a prebuilt NAS
- **Decision:** Build a NAS in a Jonsbo N4 (6× 3.5" + 2× 2.5" bays, ~$109) on an ASRock B760M Pro-A D4, running TrueNAS SCALE and Jellyfin.
- **Why:** Prebuilt NAS boxes (Synology DS425+, UGREEN) limit what I can run and eventually lose vendor support. TrueNAS on my own hardware is open-ended.
- **Board choice:** The ASRock was the cheapest of the three micro-ATX DDR4 boards I compared (vs. the ASUS B760M-AYW WIFI D4 II and MSI PRO B760M-P DDR4), and it has two x16 slots. It has 4 SATA ports, so I'll add a SATA expansion card to fill all 8 bays. No Wi-Fi needed.
- **RAM:** Reuse the gaming PC's current DDR4 sticks when I upgrade that PC's RAM.

### ADR-012: Lab VMs on the gaming PC, Splunk always on
- **Decision:** Run attacker/victim VMs on demand on the gaming PC and send their logs to the always-on Splunk box.
- **Why:** The gaming PC has the horsepower but shouldn't run 24/7 servers. Only the SIEM has to be always on.

### ADR-013: Key-only SSH on the firewall
- **Decision:** Enable SSH on OPNsense with key-based auth only; password login disabled.
- **Why:** Removes password brute-forcing as a way in to the most critical device on the network.

### ADR-014: Hold back Realtek tunables until needed
- **Decision:** Install the `os-realtek-re` plugin but don't apply its tunables yet.
- **Why:** The firewall dropped LAN/DHCP once (see [Incidents](#incidents-and-known-issues)) but has been stable since a reboot. I don't want to change a stable system without evidence. If the drops come back, I'll apply the tunables.

### ADR-015: Compact 10-inch rack (under consideration)
- **Decision (pending):** Consolidate the switch and up to three mini PCs into a 10-inch rack, possibly using spare bays for NAS drives.
- **Why:** Everything has to stay hidden in the living room. A rack is neater, saves space and is easier to move.
- **Constraints:** About $150–200 per box. Lenovo ThinkCentre M720q is a candidate alongside OptiPlex Micros.

---

## Setup notes

### OPNsense firewall build
1. Removed the Wi-Fi card from the OptiPlex 3050 Micro.
2. Installed the Intel i226-V 2.5GbE adapter in the M.2 A+E slot.
3. Installed OPNsense; both NICs were detected (`igc0`, `re0`).
4. Ran the initial setup wizard.
5. Tested behind the ASUS before going live.

### Cutover (2026-11-18)
1. Moved the firewall to sit directly behind the bridged Xfinity gateway; WAN received a public IP.
2. Set the OPNsense LAN to `192.168.50.1` and kept the existing `/24`.
3. Switched the ASUS to access point mode at `192.168.50.2`.

### Post-cutover hardening checklist
- [x] Re-enabled blocking of private networks on the WAN interface
- [x] Backed up the configuration
- [x] Updated firmware
- [x] Enabled SSH
- [x] Switched SSH to key-only; disabled password login

---

## Incidents and known issues

| Date | Issue | Resolution | Follow-up |
|---|---|---|---|
| 2026-11-21 | OPNsense stopped serving LAN/DHCP | Fixed by a reboot; stable since | `os-realtek-re` installed; tunables held back unless it happens again ([ADR-014](#adr-014-hold-back-realtek-tunables-until-needed)) |

---

## Roadmap

### Phase 1 · Network foundation
- [x] Bridge the Xfinity gateway (no double NAT)
- [x] Deploy the ASUS BQ16 Pro
- [x] Build the OPNsense firewall
- [x] Cut over to OPNsense; ASUS to AP mode
- [x] Post-cutover hardening
- [ ] Create trusted, IoT and guest VLANs on OPNsense and the GS108Ev4
- [ ] Map the ASUS SSIDs to VLANs
- [ ] Write inter-VLAN firewall rules (IoT and guest can't reach trusted or management)
- [ ] Deploy AdGuard Home for DNS filtering

### Phase 2 · Compute and SOC lab
- [ ] Buy the Proxmox host (mini PC #2)
- [ ] Install Proxmox VE
- [ ] Deploy the Splunk SIEM VM
- [ ] Forward OPNsense logs to Splunk
- [ ] Forward logs from lab VMs on the gaming PC to Splunk

### Phase 3 · Storage and media
- [ ] Build the DIY NAS (Jonsbo N4 + ASRock B760M Pro-A D4 + SATA card)
- [ ] Migrate TrueNAS and Immich off the laptop
- [ ] Deploy Jellyfin with remote streaming
- [ ] Set up Cloudflare Tunnel for Immich
- [ ] Repurpose the old TrueNAS laptop

### Phase 4 · Polish
- [ ] Decide on the 10-inch rack
- [ ] Self-host the portfolio site
- [ ] Redeploy cleanly after the move

---

## Lessons learned

- **Bridge the ISP gateway early.** Double NAT caused most of my early remote-access problems.
- **Back up credentials and databases, not just files.** Losing one database password cost me my whole Immich library.
- **Keep the firewall on its own box.** Lab experiments should never take down the household internet.
- **Stage risky changes.** Testing OPNsense behind the existing router made the cutover uneventful.
- **Don't fix what isn't broken.** One incident isn't a pattern; collect evidence before applying low-level tunables.
- **Buy used enterprise mini PCs.** An $87 OptiPlex plus an Intel NIC makes a capable firewall.

---

## Changelog

| Date | Change |
|---|---|
| 2026-11-07 | ASUS BQ16 Pro as the main router; Xfinity gateway in bridge mode; default and IoT Wi-Fi networks |
| 2026-11-16 | OptiPlex 3050 Micro arrives for the firewall build |
| 2026-11-18 | OPNsense installed, tested and cut over; ASUS moves to AP mode; post-cutover hardening; key-only SSH |
| 2026-11-20 | NAS parts chosen: Jonsbo N4 + ASRock B760M Pro-A D4 |
| 2026-11-21 | Incident: firewall LAN/DHCP drop, fixed by a reboot |
| 2026-11-23 | `os-realtek-re` plugin installed; tunables held back |
| 2026-12-01 | This README created |
