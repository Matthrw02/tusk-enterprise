# ProxLab — Personal Homelab
 
A Proxmox VE homelab built to simulate a real-world IT infrastructure environment with virtualization, containerization, and centralized storage.
 
## Overview
 
ProxLab runs on a single HP EliteDesk 805 G6 Mini and consolidates hypervisor, NAS, and container services into one host. The goal is hands-on experience with the same stack used in production environments: virtualization, ZFS storage, reverse proxy, monitoring, and self-hosted services.
 
## Hardware
 
| Component | Spec |
| --- | --- |
| Host | HP EliteDesk 805 G6 Mini |
| CPU | AMD Ryzen 5 4650GE |
| Memory | 32 GB DDR4 |
| Boot | 1 TB NVMe (Proxmox OS) |
| Fast Storage | 2 TB NVMe |
| Bulk/Backup | 2 TB SATA SSD |
 
## Architecture
 
- **Proxmox VE** — Type-1 hypervisor managing all VMs and storage
- **TrueNAS Scale VM** — File storage, SMB shares, ZFS snapshots
- **Docker VM** — Containerized application host
## Storage Design
 
- 2 TB NVMe → primary ZFS pool (fast tier) for media and active data
- 2 TB SATA → backup pool with ZFS snapshots and replication from the primary pool
## Services
 
| Service | Host | Purpose |
| --- | --- | --- |
| TrueNAS Scale | TrueNAS VM | File storage, SMB shares, ZFS management |
| Nextcloud | Docker VM | Self-hosted file sync and photo backup (Google Drive replacement) |
| Nginx Proxy Manager | Docker VM | Reverse proxy and SSL termination for internal services |
| Uptime Kuma | Docker VM | Service uptime monitoring and alerting |
| Heimdall | Docker VM | Centralized homelab dashboard |
| Portainer | Docker VM | Web UI for Docker container management |
| Watchtower | Docker VM | Automated container image updates |
| Komga | Docker VM | Self-hosted manga/comic server |
| Tailscale | Docker VM | Secure remote access via WireGuard-based mesh VPN |
 
## Skills Demonstrated
 
- Hypervisor installation and VM lifecycle management (Proxmox VE)
- ZFS pool design, datasets, snapshots, and replication
- NAS configuration and SMB share management (TrueNAS Scale)
- Docker containerization and multi-service deployment
- Reverse proxy and SSL configuration (Nginx Proxy Manager)
- Service monitoring and uptime alerting (Uptime Kuma)
- Secure remote access via mesh VPN (Tailscale / WireGuard)
- Network segmentation and homelab cabling
## Repository Layout
 
```
proxlab/
├── proxmox/      # Host configuration notes
├── truenas/      # NAS setup and share config
├── docker/       # Compose files and container configs
└── networking/   # Network diagrams and config
```
 
## Roadmap
 
- [ ] Grafana + Prometheus metrics stack
- [ ] Automated off-host ZFS backup target
- [ ] Pi-hole for network-wide DNS filtering
