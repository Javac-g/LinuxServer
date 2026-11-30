# Advanced Networking & Traffic Routing Track

**Status:** Planned / permanent curriculum expansion  
**Scope:** Owned or explicitly authorized systems and labs only  
**Purpose:** Build deep Linux/networking proficiency: routing, packet flow, traffic redirection, proxies, tunnels, VPNs, cloud networking, and systematic diagnosis.

---

## 1. Target capability

The learner should eventually be able to answer and verify questions such as:

- Which interface will a packet leave through?
- Which route wins and why?
- Is traffic being routed, bridged, proxied, tunneled, or NATed?
- Why can Server A reach Server B but not Server C?
- Why does a service work on localhost but not remotely?
- Is a firewall dropping packets?
- Is DNS resolving to the wrong endpoint?
- Is a reverse proxy forwarding the correct host/headers?
- Is an SSH tunnel listening on the local or remote side?
- Is NAT rewriting source or destination addresses?
- Is a cloud route table, security group, or host firewall blocking traffic?
- Is a VPN changing route selection?
- Is traffic flowing through the expected bastion, proxy, load balancer, or gateway?

The final goal is:

> Given a Linux host and a network path, inspect how packets move, understand why they move that way, alter the path safely in an authorized lab, and verify the result.

---

## 2. Core command set

The learner must become fluent with:

```bash
ip addr
ip link
ip route
ip rule
ss
ping
traceroute
tracepath
dig
host
nslookup
nc
curl
tcpdump
nft
sysctl
ethtool
arp
ip neigh
```

Later:

```bash
conntrack
bridge
tc
iptables
wg
ip netns
```

---

## 3. Networking foundations

### Must understand

- OSI/TCP-IP practical model
- Ethernet frames
- MAC addresses
- ARP / neighbor discovery
- IPv4
- IPv6
- subnet masks
- CIDR
- network/broadcast concepts
- gateways
- route tables
- longest-prefix match
- default route
- metrics
- ports
- sockets
- TCP
- UDP
- ICMP
- DNS
- MTU
- fragmentation concepts

### Required exercises

- identify all interfaces
- identify assigned addresses
- identify default gateway
- inspect local route table
- explain why a specific route is selected
- compare loopback vs external interfaces
- inspect neighbor table
- trace packets toward multiple destinations

---

## 4. Service binding and reachability

Understand the difference between:

```text
127.0.0.1:8080
0.0.0.0:8080
<private-ip>:8080
<public-ip>:8080
[::]:8080
```

Required labs:

- bind a test service to loopback only
- bind to all interfaces
- bind to a single interface
- verify with `ss -lntp`
- test from localhost
- test from another host
- explain each result

---

## 5. Routing

### Topics

- local routing table
- connected routes
- static routes
- default route
- route metrics
- longest-prefix match
- multiple interfaces
- multiple gateways
- asymmetric routing
- policy routing
- source-based routing
- routing tables beyond `main`

### Commands

```bash
ip route
ip route get
ip rule
ip route show table all
```

### Required labs

- add/remove a temporary static route
- prove which route a destination uses
- create multiple routes with different metrics
- inspect behavior with multiple interfaces
- create a policy-routing rule in a safe lab
- document why a selected route wins

---

## 6. IP forwarding

Understand Linux as a router.

Topics:

- host vs router behavior
- kernel IP forwarding
- `net.ipv4.ip_forward`
- forwarding between interfaces
- IPv6 forwarding concepts

Required lab:

```text
Client
  ↓
Linux Router
  ↓
Server
```

The learner should configure an authorized multi-host or namespace lab where one Linux system forwards traffic between two networks.

---

## 7. NAT

### Topics

- NAT purpose
- source NAT
- destination NAT
- masquerading
- port forwarding
- connection tracking
- stateful behavior

Concepts:

```text
SNAT
DNAT
MASQUERADE
```

Required labs:

- build a private network behind a Linux router
- provide outbound access with SNAT/MASQUERADE
- forward a selected port with DNAT in a lab
- observe rewritten traffic with packet capture
- verify connection state

---

## 8. nftables / firewalling

Deepen beyond UFW.

Topics:

- tables
- chains
- hooks
- priorities
- input
- output
- forward
- stateful rules
- connection tracking
- filtering vs NAT

Required labs:

- inspect full ruleset
- build minimal filtering rules in a lab
- allow established/related flows
- block selected traffic
- allow forwarding between controlled networks
- combine routing + firewall + NAT

---

## 9. Packet capture and analysis

### Tools

```bash
tcpdump
Wireshark
```

### Skills

- select interface
- filter by host
- filter by port
- filter TCP/UDP/ICMP
- read SYN/SYN-ACK/ACK
- identify retransmissions conceptually
- identify DNS queries/replies
- compare expected vs actual packet path

Required exercises:

- capture an SSH connection
- capture a DNS lookup
- capture HTTP traffic in a lab
- inspect failed TCP connection attempts
- compare timeout vs refused at packet level

---

## 10. Proxies and reverse proxies

### Forward proxy

Understand:

```text
Client
  ↓
Proxy
  ↓
Internet / target
```

### Reverse proxy

Understand:

```text
Client
  ↓
Reverse Proxy
  ↓
Backend Server
```

Required technologies:

- Nginx reverse proxy
- HTTP proxy concepts
- SOCKS concepts

Required labs:

- route requests through Nginx
- proxy to multiple backends
- inspect forwarded headers
- troubleshoot incorrect Host/X-Forwarded-* behavior

---

## 11. SSH tunneling

Deep practical understanding of:

### Local forwarding

```bash
ssh -L
```

### Remote forwarding

```bash
ssh -R
```

### Dynamic forwarding

```bash
ssh -D
```

For every tunnel, explain:

- where the listening socket exists
- what destination is contacted
- which machine initiates the final connection
- what traffic is encrypted
- what authentication is used

Required labs:

- expose a remote private service locally
- expose a local lab service to a remote authorized host
- create a SOCKS proxy for lab browsing/requests
- verify listeners with `ss`
- inspect traffic path

---

## 12. Bastions and jump hosts

Architecture:

```text
Workstation
   ↓
Bastion
   ↓
Private Server
```

Skills:

```bash
ssh -J
```

and:

```text
ProxyJump
```

in `~/.ssh/config`.

Required labs:

- connect to a private host through a bastion
- transfer a file through the authorized path
- troubleshoot failed jump-host authentication
- use distinct keys for different hops

---

## 13. VPNs

### Primary technology

WireGuard.

Topics:

- peer model
- public/private keys
- tunnel interface
- AllowedIPs
- route insertion
- full tunnel vs split tunnel
- forwarding
- NAT interaction
- DNS interaction

Required labs:

- point-to-point WireGuard tunnel
- client-to-server VPN
- route a private subnet through WireGuard
- verify route changes
- inspect tunnel state
- troubleshoot handshake and routing problems

---

## 14. Network namespaces

This is a core advanced lab tool.

Topics:

- network namespace
- veth pair
- virtual Ethernet
- namespace routing
- bridges

Commands:

```bash
ip netns
ip link
bridge
```

Required lab:

```text
namespace A
    │
  veth
    │
Linux router namespace
    │
  veth
    │
namespace B
```

Use this to practice routing, forwarding, firewalling, NAT, and packet capture without needing multiple real servers.

---

## 15. Linux bridges

Understand:

- L2 switching
- bridges
- veth devices
- bridge membership
- MAC learning concepts

Required labs:

- create a Linux bridge
- connect namespaces to the bridge
- compare bridged vs routed designs

---

## 16. Multi-server rerouting labs

Authorized lab scenarios should include:

### Scenario A — Reverse proxy reroute

```text
Client
  ↓
Server A
  ↓
Nginx reverse proxy
  ↓
Server B
```

### Scenario B — Router host

```text
Client Network
  ↓
Linux Router
  ↓
Server Network
```

### Scenario C — Bastion path

```text
Workstation
  ↓
Bastion
  ↓
Private Server
```

### Scenario D — VPN path

```text
Laptop
  ↓
WireGuard
  ↓
Gateway
  ↓
Private Service
```

### Scenario E — NAT/port forwarding

```text
External Client
  ↓
Gateway:443
  ↓ DNAT
Internal Server:8443
```

The learner must document the packet path for each scenario.

---

## 17. DNS and traffic steering

Understand:

- A/AAAA records
- CNAME
- TTL
- resolver caching
- authoritative vs recursive DNS
- split DNS concepts
- DNS-based traffic steering
- why DNS is not the same as routing

Required labs:

- change a lab DNS record
- observe TTL/caching effects
- diagnose wrong endpoint caused by DNS
- compare DNS redirection with proxying/routing

---

## 18. Load balancing

Topics:

- L4 vs L7
- health checks
- backend pools
- failover
- sticky sessions concepts
- reverse proxy/load balancer distinction

Lab:

```text
Client
   ↓
Load Balancer
  / \
A   B
```

Required tasks:

- run two backend services
- distribute requests
- disable one backend
- observe failover

---

## 19. Cloud networking

### DigitalOcean

Learn:

- public interfaces
- private/VPC networking
- cloud firewall
- load balancer
- floating/reserved IP concepts where applicable

### AWS later

Learn:

- VPC
- subnet
- route table
- Internet Gateway
- NAT Gateway
- Security Groups
- NACLs
- Elastic IP
- ALB/NLB
- VPC peering concepts
- Transit Gateway concepts later

Goal: map cloud abstractions back to Linux/networking fundamentals.

---

## 20. Container networking

Topics:

- Docker bridge networking
- published ports
- container DNS
- host networking
- namespaces
- veth pairs
- NAT created by container runtime

Required labs:

- inspect Docker network interfaces
- map container ports
- trace traffic from host to container
- compare host and bridge networking

---

## 21. Kubernetes networking later

Only after strong Linux + Docker networking fundamentals.

Topics:

- pod networking
- service networking
- ClusterIP
- NodePort
- LoadBalancer
- ingress
- CNI
- kube-proxy concepts
- NetworkPolicy

Goal: understand Kubernetes networking as an abstraction over concepts already learned.

---

## 22. Troubleshooting methodology

Always investigate from evidence.

Suggested order:

1. Is the service running?
2. Where is it listening?
3. Is the address correct?
4. Is DNS resolving correctly?
5. Is there a route?
6. Which route wins?
7. Can packets leave?
8. Do packets arrive?
9. Is a firewall dropping them?
10. Is NAT rewriting them?
11. Is a proxy/tunnel involved?
12. Does the return path work?
13. What does packet capture show?

Do not change random settings until the failure domain is understood.

---

## 23. Completion standard

This track is not complete until the learner can:

- explain packet paths;
- inspect routing;
- safely change routes in a lab;
- configure forwarding;
- configure NAT in an authorized lab;
- inspect nftables;
- capture and interpret traffic;
- build and troubleshoot SSH tunnels;
- use bastions;
- build a WireGuard lab;
- use namespaces and veth pairs;
- build routed and bridged topologies;
- configure reverse proxies;
- troubleshoot DNS vs routing vs firewall vs application failures;
- understand equivalent cloud networking constructs.

The objective is deep professional Linux/networking fluency.

