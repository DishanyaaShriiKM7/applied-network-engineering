# Lab 01: Flat LAN Baseline Configurations & Core Infrastructure Services

## 1. Executive Summary
This laboratory outlines the foundational deployment of a flat Layer 2 local area network utilizing a Cisco Catalyst 2960-24TT switch and a Cisco 2911 Integrated Services Router (ISR) serving as the single default gateway. The environment eliminates administrative scaling overheads and manual configuration errors by implementing automated IP address allocation across client endpoints via a local DHCP staging system.

---

## 2. Topology Design & Port Allocation Principles
In highly managed enterprise infrastructures, hardware deployments avoid opportunistic cabling. Strategic port mapping forms the basis for structured network operational predictability and simplified physical troubleshooting.

### Port Clustering Mapping
Port allocations conform to strict engineering tiers. Grouping physical interfaces chronologically prevents cable chaos ("spaghetti monsters") and isolates access layer systems from backbone links:
* **Ports FastEthernet 0/1 – 0/2:** Allocated to localized Network Infrastructure Core components (e.g., Central Servers, Gateways).
* **Ports FastEthernet 0/3 – 0/5:** Structured for localized Access Tiers containing end-user client machines (PC-A, PC-B, PC-C).
* **Infrastructure Uplinks (GigabitEthernet):** Reserved for interconnecting boundaries where line-rate high-throughput aggregation is critical to downstream capacity.

### Hardware Speed and Duplex Misnegotiation Risk
Interconnecting a native GigabitEthernet interface (1,000 Mbps) with a legacy FastEthernet interface (100 Mbps) triggers the IEEE 802.3u Auto-Negotiation sublayer protocol, forcing a fallback to 100 Mbps. This creates systemic performance liabilities:
1. **Throughput Funneling (The Bottleneck Effect):** Accumulated line-rate demands from downstream hosts saturate structural egress memory buffers, inducing tail drops, high latency, session timeouts, and severe packet discard rates.
2. **Duplex Mismatches:** Failures in physical layer signaling can trap one device in Full-Duplex and its neighbor in Half-Duplex (CSMA/CD protocol state). This results in a catastrophic accumulation of Late Collisions, Cyclic Redundancy Check (CRC) errors, and Input Frame corruption.

---

## 3. Network Topology Layout
Below is the structural framework deployed within Cisco Packet Tracer:

![Network Topology Layout](images/topology.png)

---

## 4. Cisco IOS Command Blueprints

### Core Router Gateway Activation
Unlike plug-and-play Layer 2 network switches, all physical routing interfaces on a Cisco Router initialize in an "administrative shutdown" state for network defense and loop avoidance. The deterministic blueprint to bring the Layer 3 boundary to operational life uses this exact command sequence:

```text
Router> enable
Router# configure terminal
Router(config)# interface GigabitEthernet 0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown