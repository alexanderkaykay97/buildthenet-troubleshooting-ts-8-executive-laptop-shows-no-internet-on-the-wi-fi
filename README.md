# Troubleshooting #8: Executive Laptop Shows "No Internet" on the Wi-Fi

_Level: Easy — BuildTheNet 3D Sandbox troubleshooting — Host configuration_

**Status: Verified.** Completed on 2026-12-02; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-02. Built in a simulation — no physical or production equipment was involved.

## The ticket

**Reported symptom:** Laptop-1 is associated to the exec Wi-Fi but reaches nothing, not even the gateway.

Helpdesk Ticket #108: Laptop-1 joined the executive WLAN but shows "No Internet" and cannot open the mail server. The exec WLAN has no DHCP scope by design: exec devices use static addresses from the reservation sheet (Laptop-1 = 192.168.50.10). Tablet-1 on the same AP works.

_Area: Host configuration_

## Required resolution

Configure Laptop-1 per the reservation sheet so it reaches Mail-Server, without changing the AP, the router or Tablet-1.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Laptop-1 to Mail-Server works | Passed | Sandbox check |
| 2 | Laptop-1 to Exec-Router works | Passed | Sandbox check |
| 3 | Tablet-1 to Mail-Server still works | Passed | Sandbox check |
| 4 | Tablet-1 keeps its documented addressing | Passed | Sandbox check |
| 5 | Exec-Router keeps its documented addressing | Passed | Sandbox check |
| 6 | Mail-Server keeps its documented addressing | Passed | Sandbox check |
| 7 | The ticket's service requirement is met | Passed | Sandbox check |

## Root cause

Laptop-1 has fallen back to a 169.254.x.x link-local address with no gateway because no static address was set.

## The fix

What was changed to resolve the ticket, compared with the network as it was reported:

Compared with the starting topology, the learner changed the configuration of 1 device.

**Laptop-1**

```diff
  interface Wireless0
-  ip address 169.254.23.7 255.255.0.0
+  ip address 192.168.50.10 255.255.255.0
+ default-gateway 192.168.50.1
+ dns-server 10.50.0.25
```

## Result

Every check passed on this snapshot:

> Laptop-1 has its reserved address, mask and gateway, and reaches Mail-Server.

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Laptop-1 | Wireless0 | 192.168.50.10/24 | 255.255.255.0 | VLAN 1 | 192.168.50.1 |
| Tablet-1 | Wireless0 | 192.168.50.11/24 | 255.255.255.0 | VLAN 1 | 192.168.50.1 |
| Exec-Router | GigabitEthernet0/0 | 192.168.50.1/24 | 255.255.255.0 | routed |  |
| Exec-Router | GigabitEthernet0/1 | 10.50.0.1/24 | 255.255.255.0 | routed |  |
| Mail-Server | FastEthernet0 | 10.50.0.25/24 | 255.255.255.0 | VLAN 1 | 10.50.0.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Exec-Router](configs/Exec-Router.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
