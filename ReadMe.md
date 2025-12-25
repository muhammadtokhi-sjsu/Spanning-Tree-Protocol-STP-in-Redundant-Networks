# Spanning Tree Protocol (STP) in Redundant Networks

This lab explores the behavior of Ethernet networks with redundant links and demonstrates how **Spanning Tree Protocol (STP)** prevents network loops while preserving link redundancy.

---

## Task 1: Topology Design

![Task 1 Topology](topology-task1.png)

This topology consists of multiple interconnected switches and end devices designed to introduce potential redundancy loops.

---

## Task 2: Observe Loop Problems

**Setup:**  
- Full-duplex connections  
- STP disabled on all switches  
- Continuous ping from PC0 to PC1 using `ping -t 192.168.1.2`

### Observations

- Continuous ping results in **ARP storms** and unresolvable ARP requests.  
- PC0’s ARP table is never populated because ARP replies cannot be resolved.  
- Switch MAC address tables show multiple MAC addresses associated with the same port.

Example MAC table behavior:

![Task 2 MAC Table Anomalies](task2-mac-table2.png)

- Switch 4:  
  - MAC `0003.e483.198d` → Port `Fa2/1`  
  - MAC `0030.a357.d5bb` → Port `Fa2/1`  
- Switch 2 shows similar anomalies with multiple MAC addresses mapped to one interface.

### Analysis

When STP is disabled, broadcast frames loop indefinitely, creating a **broadcast/ARP storm** that congests the network and destabilizes MAC learning, eventually causing significant packet loss and timeouts.

---

## Task 3: Enable STP

After enabling STP, the switches elect a **root bridge** to maintain a loop-free logical topology.

![Root Bridge Election (S2)](task3-root-bridge.png)

### Questions

**Which switch is the root bridge?**  
Switch 2 is elected as the root bridge.

**What is its Bridge ID (priority + MAC)?**
- Priority: `32769`  
- MAC Address: `0x000.0C92.41E9` (`210,911,721` decimal)  
- Bridge ID = `210,911,721 + 32769 = 210,944,490`

Although all switches share the same priority, Switch 2 has the **lowest numerical MAC address**, so it becomes the root bridge.

---

## Task 4: Analyze Port Roles

![Port Roles Diagram](task4-port-roles.png)

Each switch port assumes one of the following roles:

- **Root Port (RP):**  
  The lowest-cost path from a non-root switch to the root bridge. It is the primary port for forwarding packets towards the root.

- **Designated Port (DP):**  
  Forwards traffic away from the root bridge on a given segment. All ports on the root bridge are designated ports.

- **Blocked Port:**  
  Remains in a non-forwarding state to prevent loops by disabling redundant paths that would otherwise create cycles.

### Diagram of Port Roles:

![Port Roles Diagram](diagram1.png)

---

## Task 5: Manipulate Root Bridge Election

### Ping Performance with S2 as Root

![Ping with S2 as Root](port2root.png)

Switch 2 initially acts as the root bridge, and STP selects a loop-free set of forwarding links based on path cost.

### Forcing S1 as Root

Switch 1 priority is set to `4096`, making S1 the new root bridge.

![New Topology with S1 as Root](s1roottopology.png)

**Topology changes:**

- Links `S2 ↔ S4` and `S4 ↔ S3` become **blocked**.  
- Link `S1 ↔ S4` becomes **forwarding/open**.  
- `S3` must now traverse **three hops** to communicate with `S4`, compared to two hops in the previous topology.

### Diagram of New Topology:

![New Topology with S1 as Root](diagram2.png)

### Ping Performance with S1 as Root

![Ping with S1 as Root](task5-ping-s1-root.png)

The changed root bridge and port roles alter the path and latency characteristics between hosts.

---

## Task 6: Test Redundancy

When the link between **S2 and S3** is broken:

- Default ping timeout: `2` seconds.  
- The ping request times out **8 times**.  
- Total reconvergence time: `8 × 2 = 16 seconds`.

### Ping Performance During Link Break

![Ping Performance](ping.png)

### STP Reaction and Effects

![Before Link Failure](before.png)

Before the failure, S3 uses its original root port towards S2.

![After Link Failure](after.png)

After the failure:

- Switch 3 transitions its alternative link to **forwarding**.  
- The link from `S3 → S4` is activated, and port `Fa1/1` on S3 becomes the new **Root Port (RP)**.  
- The network regains connectivity after STP reconverges.

---

## Lab Report Answers

### What happens when STP is disabled in a redundant network?

An ARP storm occurs, creating an infinite loop of broadcast traffic that congests the network and destabilizes MAC address resolution, ultimately resulting in packet drops and timeouts.

### Which switch was elected as root bridge initially, and why?

**Switch 2** was elected as the initial root bridge because, given equal priorities, it has the **lowest MAC address** among all switches.

### After forcing S1 as root, how did the topology change?

- Links `S2 → S4` and `S4 → S3` were **blocked**.  
- The `S1 → S4` link became **forwarding**.  
- `S3` now traverses **three hops** to reach `S4`, compared to two hops in the previous topology.

### What are the roles of the ports (root, designated, blocked)?

- **Root Port:**  
  The port on a non-root switch with the lowest path cost to the root bridge, used as the primary path towards the root.

- **Designated Port:**  
  The port on each segment responsible for forwarding traffic away from the root. All ports on the root bridge are designated ports.

- **Blocked Port:**  
  The port that does not forward frames, effectively disabling the link to prevent loops while still keeping it available for redundancy.

### How does STP ensure both redundancy and loop prevention?

STP allows redundant physical links to exist but **logically disables** those that would create loops by placing them in a blocked state. When a topology change occurs (e.g., link failure), STP recalculates paths and may unblock previously blocked ports, restoring connectivity while still preventing loops.

---

## Metadata

- **Author:** _Muhammad Tokhi_  
- **Course:** _CMPE 206: Network Design_  
- **University:** _San Jose State University_
- **Date:** _Fall 2025_