# Tusk Enterprise

A homelab that simulates a small business IT environment: Active Directory, network segmentation, and security monitoring on Proxmox.

Tusk Enterprise is a made-up company. I'm building it one piece at a time and documenting what I build, what breaks, and how I fix it.

## Labs

| Lab | What it covers | Status |
|---|---|---|
| [Act 1: Build the company](act-1-active-directory/) | Active Directory, DNS, DHCP, Group Policy, PowerShell, helpdesk tickets | In progress |
| [Act 2: Segment it](act-2-network/) | OPNsense firewall, VLANs, VPN | Planned |
| [Act 3: Defend it](act-3-security/) | Wazuh SIEM, simulated attacks, incident reports | Planned |
| [Act 4: Automate it](act-4-automation/) | Local AI model that helps manage the lab | Planned |

## Hardware

| Host | Hardware | Role | Status |
|---|---|---|---|
| [johnny](nodes/johnny.md) | HP EliteDesk 805 G6 Mini | Proxmox VE, runs the lab VMs | Installing |
| [lucy](nodes/lucy.md) | Raspberry Pi 4B | Monitoring and remote access | Planned |

## Act 1 design

This is the target design, not what's running yet.

```mermaid
graph TD
  Router[Home router] --- johnny
  Router --- lucy["lucy: Uptime Kuma, Tailscale"]
  subgraph johnny["johnny: Proxmox VE"]
    DC01["DC01: AD DS, DNS, DHCP"] --- CL01["CL01: Windows 11 client"]
  end
  lucy -. monitors .-> johnny
```

## Previous version

This repo started as ProxLab, a homelab running TrueNAS, Docker, and self-hosted services. Those docs are in [archive/proxlab](archive/proxlab/).

## AI use

I used AI (Claude) to restructure this repo, write the starting docs, and archive the old ProxLab docs. I build the lab and write the updates from here on myself.
