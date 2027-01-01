# Act 1: Build the company

**Status:** In progress

## Goal

A working Windows domain with a joined Windows 11 client, managed the way a small business would do it.

## Plan

- [ ] Proxmox VE installed on [johnny](../nodes/johnny.md)
- [ ] Isolated lab network created
- [ ] `DC01`: Windows Server 2022 with AD DS, DNS, and DHCP (NetBIOS name `TUSK`)
- [ ] OUs, security groups, and about 20 users created from a CSV with PowerShell
- [ ] Group Policy: password and lockout policy, mapped drive, user restrictions
- [ ] `CL01`: Windows 11 joined to the domain, policies confirmed with `gpresult`
- [ ] Break and fix: account lockout
- [ ] Break and fix: wrong DNS server on the client

**Later:** a second domain controller, PowerShell onboarding and offboarding, and osTicket.

## What I built

Not built yet.

## What broke and how I fixed it

Nothing logged yet.
