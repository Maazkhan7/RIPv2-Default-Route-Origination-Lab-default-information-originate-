# 🌐 RIPv2 Default Route Origination Lab (`default-information originate`)

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![RIP](https://img.shields.io/badge/Protocol-RIPv2-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Focus-Default%20Route%20Origination-purple?style=for-the-badge)

> A hands-on Cisco Packet Tracer lab demonstrating how **`default-information originate`** lets an entire RIPv2 domain reach networks it knows nothing about — using a single injected default route instead of full route redistribution.

---

## 📖 Overview

RIP has no built-in awareness of anything outside the networks explicitly advertised into it. In real networks, an edge router usually connects to an ISP, the internet, or another autonomous system that can't (and shouldn't) be fully redistributed into an internal routing protocol. This lab simulates exactly that scenario: three "external" networks are built using loopback interfaces on one router and deliberately kept out of RIP. A default route is then injected into the RIP domain from a different router, proving that every router in the domain can reach those external networks with zero specific route knowledge.

**Goals of this lab:**
- Simulate external/unknown networks using loopback interfaces, excluded from RIP
- Configure a static default route pointing toward those networks
- Use `default-information originate` to inject that default route into the RIP domain
- Verify that every router in the domain automatically learns a RIP default route
- Prove full reachability to the "unknown" networks using `traceroute`

---

## 🗺️ Network Topology

![Network topology](images/topology.png)

```
   Loopback1: 10.1.1.1/32
   Loopback2: 20.1.1.1/32          1.1.1.0/24              2.1.1.0/24
   Loopback3: 30.1.1.1/32     ┌────────────────────┐  ┌────────────────────┐
        (simulated            │                    │  │                    │
     external networks)  [   R1   ]════════════[   R2   ]════════════[   R3   ]
                            2911                    2911                  2911
                              │                                            │
                          Gi0/0 192.168.1.1/24                    Gi0/0 192.168.2.1/24
                              │                                            │
                         [Switch0]                                   [Switch1]
                         /   |   \                                   /   |   \
                   PC1  PC2  PC3                                PC4  PC5  PC6
              192.168.1.2–4/24                              192.168.2.2–4/24

   Routing Protocol : RIPv2 (no auto-summary)
   R2 injects a default route (0.0.0.0/0) into RIP → both R1 and R3 learn it automatically
```

| Device | Role                                                    |
|--------|-----------------------------------------------------------|
| R1     | Edge router – LAN1 (192.168.1.0/24) + 3 loopbacks simulating **external networks not advertised in RIP** |
| R2     | Middle router — holds the static default route and **originates** it into RIP |
| R3     | Edge router – LAN2 (192.168.2.0/24), learns the default route purely via RIP |

---

## 🧾 IP Addressing Table

| Device | Interface   | IP Address     | Subnet Mask       | Connected To / Purpose        |
|--------|-------------|-----------------|---------------------|----------------------------------|
| R1     | Gi0/0       | 192.168.1.1     | 255.255.255.0       | Switch0 (LAN1)                  |
| R1     | S0/0/0      | 1.1.1.1         | 255.255.255.0       | R2                               |
| R1     | Loopback1   | 10.1.1.1        | 255.255.255.255     | Simulated external network 1    |
| R1     | Loopback2   | 20.1.1.1        | 255.255.255.255     | Simulated external network 2    |
| R1     | Loopback3   | 30.1.1.1        | 255.255.255.255     | Simulated external network 3    |
| R2     | S0/0/0      | 1.1.1.2         | 255.255.255.0       | R1                               |
| R2     | S0/0/1      | 2.1.1.1         | 255.255.255.0       | R3                               |
| R3     | S0/0/1      | 2.1.1.2         | 255.255.255.0       | R2                               |
| R3     | Gi0/0       | 192.168.2.1     | 255.255.255.0       | Switch1 (LAN2)                  |
| PC1–3  | NIC         | 192.168.1.2–4   | 255.255.255.0       | DHCP/static via R1               |
| PC4–6  | NIC         | 192.168.2.2–4   | 255.255.255.0       | DHCP/static via R3               |

> 🔑 **Important:** The loopback networks (`10.1.1.0/24`, `20.1.1.0/24`, `30.1.1.0/24`) are **never** added to R1's `router rip` network statements. They exist purely as directly-connected networks on R1 — simulating something like an ISP handoff or a separate autonomous system that shouldn't be fully redistributed.

---

## ⚙️ Key CLI Configuration

### 🔹 R1 — Loopbacks simulating external networks (kept OUT of RIP)
```
R1(config)#interface loopback 1
R1(config-if)#ip address 10.1.1.1 255.255.255.255

R1(config)#interface loopback 2
R1(config-if)#ip address 20.1.1.1 255.255.255.255

R1(config)#interface loopback 3
R1(config-if)#ip address 30.1.1.1 255.255.255.255

R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#no auto-summary
R1(config-router)#network 1.1.1.0
R1(config-router)#network 192.168.1.0
! Note: loopback networks are intentionally NOT added here
```

### 🔹 R2 — Static default route + RIP origination (the core of this lab)
```
R2(config)#ip route 0.0.0.0 0.0.0.0 1.1.1.1
```
```
R2(config)#router rip
R2(config-router)#default-information originate
```
> This single command tells RIP to advertise a `0.0.0.0/0` default route to every RIP neighbor — regardless of whether RIP itself has a route matching that destination. It simply re-advertises R2's own static default route into the RIP domain.

### 🔹 R3 — Standard RIP configuration
```
R3(config)#router rip
R3(config-router)#version 2
R3(config-router)#no auto-summary
R3(config-router)#network 2.1.1.0
R3(config-router)#network 192.168.2.0
```

---

## 🔍 Verification & Test Scenarios

### 1️⃣ R2 — the source of the default route
```
R2#show ip route
S*   0.0.0.0/0 [1/0] via 1.1.1.1
     Gateway of last resort is 1.1.1.1 to network 0.0.0.0
```
> R2's own static default route (AD 1) points toward R1.

### 2️⃣ R3 — receives the default route purely through RIP
```
R3#show ip route
     Gateway of last resort is 2.1.1.1 to network 0.0.0.0
R    1.1.1.0/24 [120/1] via 2.1.1.1, Serial0/0/1
R    192.168.1.0/24 [120/2] via 2.1.1.1, Serial0/0/1
R*   0.0.0.0/0 [120/1] via 2.1.1.1, Serial0/0/1        ← RIP-injected default route
```
> **Observation:** R3 has **no specific route** to `10.1.1.0`, `20.1.1.0`, or `30.1.1.0` anywhere in its table — yet it now has a candidate default route (`R*`) learned purely via RIP, pointing back through R2.

### 3️⃣ R1 — also receives the default route back from R2
```
R1#show ip route
     Gateway of last resort is 1.1.1.2 to network 0.0.0.0
R    2.1.1.0/24 [120/1] via 1.1.1.2, Serial0/0/0
R    192.168.2.0/24 [120/2] via 1.1.1.2, Serial0/0/0
R*   0.0.0.0/0 [120/1] via 1.1.1.2, Serial0/0/0
```
> Even R1 — the router that *hosts* the simulated external networks — receives the RIP-propagated default route, confirming `default-information originate` floods the default route to **every** RIP neighbor of R2, not just downstream routers.

### 4️⃣ Proof of reachability — R3 traces to all three "unknown" networks
```
R3#traceroute 10.1.1.1
 1  2.1.1.1     0 msec   0 msec   0 msec
 2  1.1.1.1     2 msec   1 msec   2 msec

R3#traceroute 20.1.1.1
 1  2.1.1.1     16 msec  0 msec   1 msec
 2  1.1.1.1     1 msec   2 msec   0 msec

R3#traceroute 30.1.1.1
 1  2.1.1.1     8 msec   1 msec   1 msec
 2  1.1.1.1     4 msec   2 msec   2 msec
```
> **Confirmed:** R3 successfully reaches all three simulated external networks — `10.1.1.1`, `20.1.1.1`, and `30.1.1.1` — in exactly 2 hops, using nothing but the single RIP-injected default route. No specific route to any of these three networks ever existed on R3.

### 5️⃣ End-to-end LAN connectivity check
```
C:\>ping 192.168.1.2
Reply from 192.168.1.2: bytes=32 time=10ms TTL=125
Reply from 192.168.1.2: bytes=32 time=3ms TTL=125
Reply from 192.168.1.2: bytes=32 time=10ms TTL=125
Ping statistics for 192.168.1.2: Sent = 4, Received = 3, Lost = 1 (25% loss)
```
> Confirms full cross-LAN reachability between PC5 (192.168.2.0/24) and PC2 (192.168.1.0/24) across the whole RIP domain (the single lost packet is normal ARP/first-packet delay in Packet Tracer, not a routing issue).

---

## 🎯 Key Learnings

- RIP has **no automatic awareness** of anything outside its explicitly advertised networks — reaching an external network normally requires either full redistribution or a default route.
- `default-information originate` is the standard, scalable way to inject a single default route into an entire RIP domain instead of redistributing every individual external route.
- The command must be paired with an actual route to `0.0.0.0/0` on the originating router (a static default route, in this case) — RIP will not manufacture a default route out of nothing.
- The injected default route propagates to **every** RIP neighbor of the originating router, not just "downstream" ones — direction of propagation follows RIP's normal update behavior, not network topology intent.
- `show ip route` marks a RIP-learned default route with an asterisk (`R*`), indicating it is a **candidate default route** used when the "Gateway of last resort" is consulted.
- This technique keeps routing tables small and clean — a huge practical advantage over redistributing dozens or hundreds of external routes individually.

---

## ✅ Outcomes

- Built a topology that realistically simulates an "external network" scenario using loopback interfaces
- Configured and verified `default-information originate` — a real, frequently-used enterprise RIP feature
- Proved that a RIP domain can reach fully unknown networks using a single injected default route
- Verified every stage using `show ip route` and multi-target `traceroute` testing
- Confirmed full end-to-end LAN-to-LAN connectivity across the routed domain
- Added a strong, interview-relevant lab to my Cisco networking portfolio

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS (RIPv2, Static Routing, Loopback Interfaces)
- `show ip route`, `traceroute`, `ping`, `default-information originate`, `ip route`

---

## 📸 Screenshots

**R2 configuration**

![R2 configuration](images/01-r2-configuration.png)

**IP route**

![IP route](images/02-ip-route.png)

**R1 IP route**

![R1 IP route](images/03-r1-ip-route.png)

**IP route**

![IP route](images/04-ip-route.png)

**R3 traceroute**

![R3 traceroute](images/05-r3-traceroute.png)

**Ping**

![Ping](images/06-ping.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified | Network & NOC Engineer
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://www.linkedin.com/in/maazkhanms) · [GitHub](https://github.com/maazkhanms)

---

⭐ If you found this lab useful, consider starring the repo — more RIP, OSPF, EIGRP, IPv6, and routing-fundamentals labs coming in this series!
