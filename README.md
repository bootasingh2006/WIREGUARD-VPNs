# Multi-Site Hub-and-Spoke WireGuard VPN (Containerlab)

A Containerlab simulation of a hub-and-spoke WireGuard VPN. Two branch offices
(`branch-east`, `branch-west`) connect to a central hub (`hq-gw`) across an untrusted
ISP transit router (`isp`). Branches reach HQ and each other through the hub.

Author: Boota Singh

#Topology and IP Plan

| Node | Interfaces |
|---|---|
| isp | eth1 192.0.2.1/24, eth2 198.51.100.1/24, eth3 203.0.113.1/24 (IP forwarding on, no private routes) |
| hq-gw (Hub) | eth1 10.10.0.1/24 (LAN), eth2 192.0.2.2/24 (WAN), wg0 172.31.0.1/24 (UDP 51820) |
| branch-east | eth1 10.20.0.1/24 (LAN), eth2 198.51.100.2/24 (WAN), wg0 172.31.0.2/24 |
| branch-west | eth1 10.30.0.1/24 (LAN), eth2 203.0.113.2/24 (WAN), wg0 172.31.0.3/24 |
| hq-server | eth1 10.10.0.100/24, GW 10.10.0.1, HTTP :8080 serving /tmp/status.json |
| host-east | eth1 10.20.0.10/24, GW 10.20.0.1 |
| host-west | eth1 10.30.0.10/24, GW 10.30.0.1 |

#WireGuard Design

- One `wg0` on the hub with two peers, using Cryptokey Routing (`AllowedIPs`):
  - branch-east: `172.31.0.2/32, 10.20.0.0/24`
  - branch-west: `172.31.0.3/32, 10.30.0.0/24`
- Each spoke peers with the hub (`192.0.2.2:51820`) and allows
  `172.31.0.0/24, 10.10.0.0/24` plus the other branch's LAN.
- Static routes send remote LAN prefixes through `wg0` (the hub relays branch-to-branch traffic).
- Keys are generated at deploy time into `keys/` (`.key` private, `.pub` public). The public key
  is always derived from the private key, so they cannot get out of sync.
  Key files are git-ignored; `keys/.gitkeep` keeps the directory in the repo.

#Repository Structure

```
README.md
lab.clab.yml
keys/
```

#Prerequisites

- Linux or Windows WSL2, Docker Engine (or Docker Desktop with WSL integration)
- Containerlab: `bash -c "$(curl -sL https://get.containerlab.dev)"`
- WireGuard kernel support: `sudo modprobe wireguard`
  (in WSL2 it may be built into the kernel; check with
  `sudo ip link add wgtest type wireguard && sudo ip link del wgtest`)
- Internet access (`apk add` runs during deployment)

#Deploy

```bash
mkdir -p keys
sudo containerlab deploy -t lab.clab.yml --reconfigure
sleep 15
```

#Destroy

```bash
sudo containerlab destroy -t lab.clab.yml --cleanup
```

To rotate keys: `sudo rm -f keys/*.key keys/*.pub`, then deploy again with `--reconfigure`.

#Verification (5 tests)

Container prefix: `clab-wg-hub-spoke-`

### Test 1: Multi-peer hub handshake
```bash
docker exec -it clab-wg-hub-spoke-hq-gw wg show
```
Expected: `interface: wg0`, `listening port: 51820`, two peers (198.51.100.2:51820 and
203.0.113.2:51820) with their AllowedIPs, a `latest handshake`, and non-zero `received` bytes.

### Test 2: Spoke-to-hub HTTP access
```bash
docker exec -it clab-wg-hub-spoke-host-east curl -i -s http://10.10.0.100:8080/status.json
```
Expected: `HTTP/1.0 200 OK` with `{"hub":"hq-server","vpn":"operational"}`.

### Test 3: Inter-branch routing (both directions)
```bash
docker exec -it clab-wg-hub-spoke-host-east ping -c 4 10.30.0.10
docker exec -it clab-wg-hub-spoke-host-west ping -c 4 10.20.0.10
```
Expected: 4 transmitted, 4 received, 0% packet loss.

### Test 4: Traceroute over the tunnel
```bash
docker exec -it clab-wg-hub-spoke-host-west traceroute -n -w 1 10.10.0.100
```
Expected: hops 10.30.0.1, 172.31.0.1, 10.10.0.100 (no ISP addresses).

### Test 5: Cryptokey routing (AllowedIPs) spoof drop
```bash
docker exec -it clab-wg-hub-spoke-host-west sh -c "ip addr add 10.99.0.10/24 dev eth1 && ping -c 2 -W 1 -I 10.99.0.10 10.10.0.100"
```
Expected: 2 transmitted, 0 received, 100% packet loss. The hub drops the packet because
10.99.0.10 is not in branch-west's AllowedIPs.

Cleanup after Test 5: `docker exec clab-wg-hub-spoke-host-west ip addr del 10.99.0.10/24 dev eth1`

