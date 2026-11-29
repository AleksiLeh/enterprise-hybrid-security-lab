# Proxmox & OPNsense Hybrid Lab: Troubleshooting Guide

This document records key troubleshooting steps and solutions encountered while building a segmented Proxmox and OPNsense lab with VLANs (Corporate, SOC, Honeypot, Attacker) and Kea DHCPv4.

---

## 1. Traffic Visibility & Proxmox Bridge Firewall

### Symptom
`tcpdump` on OPNsense interfaces shows that DHCP discovery packets are reaching the interface (`X packets received`), but the client (e.g., Linux Mint) never receives an IP address (`DHCPDISCOVER` loop).

### Cause
Proxmox enables a firewall on virtual network interfaces (`tap` / `vnet`) by default. Even if the packet reaches the hypervisor bridge (`vmbr1`), Proxmox's internal firewall rules drop or block layer-2/layer-3 forwarding if not explicitly configured or disabled.

### Solution
1. In Proxmox, select the OPNsense virtual machine.
2. Go to **Hardware** -> **Network Device** (`net1` / `vtnet1`).
3. Ensure the **Firewall** checkbox is **unchecked**. 
4. Verify that the Proxmox bridge (`vmbr1`) itself is marked as **VLAN-aware**.

---

## 2. Port Conflicts: Dnsmasq vs. Kea DHCP (`Address already in use`)

### Symptom
Kea DHCP fails to start, and the log file (`Services: Kea DHCP: Log File`) floods with warnings:
```text
WARN [kea-dhcpv4...] DHCPSRV_OPEN_SOCKET_FAIL failed to open socket: Failed to open socket on interface vlan01, reason: Address already in use - is another DHCP server running?

Cause

Both Dnsmasq DNS & DHCP and Kea DHCPv4 try to bind to the same network port (UDP port 67) on the same interface simultaneously.
Solution

    Navigate to Services -> Dnsmasq DNS & DHCP -> Settings.

    Ensure Enable DHCP server is unchecked (disable Dnsmasq completely if using Kea).

    Alternatively, if using Dnsmasq, make sure Kea DHCPv4 is completely disabled under Services -> Kea DHCP -> Kea DHCPv4 -> Settings. Only one DHCP server can handle a specific interface at a time.

    Restart the active DHCP service and verify via logs that the socket opens successfully without error.

3. Kea DHCP Interface Binding & Socket Type
Symptom

Packets arrive at the OPNsense interface, but Kea drops or ignores them because it is either listening on the wrong interface (e.g., physical LAN instead of the VLAN interface like CORPORATE) or failing on raw sockets (raw).
Solution

    Go to Services -> Kea DHCP -> Kea DHCPv4 -> Settings.

    Under Interfaces, clear all incorrect bindings and explicitly select only the target VLAN interface (e.g., CORPORATE).

    If socket binding fails or behaves erratically on FreeBSD/VirtIO drivers, switch Socket Type from raw to udp.

    Click Apply and use the restart (Play) button in the top right corner to refresh the service daemon.
