# Headquarters and Branch Static Routing

_Level: intermediate — Branch Office & SD-WAN — Static Routing · WAN · Default Route_

**Status: Verified.** Completed on 2026-11-29; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-11-29. Built in a simulation — no physical or production equipment was involved.

## Scenario

Marlow Joinery's head office and its new workshop across town are joined by a leased line. Neither site can see the other's LAN. Route between them by hand, in both directions.

### Why it matters

A static route that works in one direction and not the other is the single most common first WAN fault. Building both sides teaches why.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Build two sites, each with its own LAN, joined by a WAN link. | Passed | Sandbox check |
| 2 | Address the WAN link from its own small subnet. | Passed | Sandbox check |
| 3 | Write static routes at HQ for the branch LAN, and at the branch for HQ. | Passed | Sandbox check |
| 4 | Give the branch a default route toward HQ. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Router-1 | Gi0/0 | 192.168.10.1/24 | 255.255.255.0 | routed |  |
| Router-1 | Gi0/1 | 10.0.0.1/30 | 255.255.255.252 | routed |  |
| Router-2 | Gi0/0 | 192.168.20.1/24 | 255.255.255.0 | routed |  |
| Router-2 | Gi0/1 | 10.0.0.2/30 | 255.255.255.252 | routed |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Router-1](configs/Router-1.txt)
- [Router-2](configs/Router-2.txt)
- [Switch-1](configs/Switch-1.txt)
- [Switch-2](configs/Switch-2.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/projects/proj-pt-07-hq-branch-static)
