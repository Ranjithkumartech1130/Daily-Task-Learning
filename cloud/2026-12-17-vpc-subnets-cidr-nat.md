# VPC Basics: CIDR, Public vs. Private Subnets and NAT

**Date:** 2026-12-17 · **Category:** Cloud

## What it is
A **VPC** (Virtual Private Cloud) is your own isolated network inside a cloud
provider. You give it an IP range written in **CIDR** notation (like `10.0.0.0/16`)
and split that range into **subnets**, each living in one availability zone.

## Why it matters
Almost every cloud architecture diagram starts with a VPC. Getting the network
layout right decides what is reachable from the internet, what is not, and whether
you can later connect to other VPCs or your office network without IP clashes.

## Key points
- **CIDR:** the number after `/` is how many bits are fixed. Smaller suffix = bigger
  range. `/16` = 65,536 addresses, `/24` = 256, `/28` = 16.
- Use private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Public subnet:** its route table sends `0.0.0.0/0` to an **internet gateway**.
  Put load balancers and bastion/NAT here.
- **Private subnet:** no direct route from the internet. App servers and databases
  live here.
- **NAT gateway:** sits in a public subnet so private instances can make *outbound*
  calls (OS updates, external APIs) while staying unreachable from outside.
- **Security groups** (stateful, per instance) and **network ACLs** (stateless, per
  subnet) add firewall rules on top of routing.
- On AWS, a VPC's IPv4 block can be between `/16` and `/28`, and each subnet
  reserves 5 addresses (the first four and the last), so a `/24` gives 251 usable IPs.
- Spread subnets across at least two availability zones for high availability.
- Plan ranges that **don't overlap** with other VPCs or on-prem networks, or peering
  and VPNs become painful.

## Example: planning subnets with Python's `ipaddress`
```python
import ipaddress

vpc = ipaddress.ip_network("10.0.0.0/16")
print(f"VPC {vpc}: {vpc.num_addresses:,} addresses")

subnets = list(vpc.subnets(new_prefix=24))     # 256 x /24 subnets
plan = {
    "public-a  (ALB, NAT)": subnets[0],
    "public-b  (ALB, NAT)": subnets[1],
    "private-a (app)": subnets[10],
    "private-b (app)": subnets[11],
    "private-a (db)": subnets[20],
    "private-b (db)": subnets[21],
}
for name, net in plan.items():
    hosts = list(net.hosts())
    print(f"{name:22} {str(net):15} first={hosts[0]}  last={hosts[-1]}")

office = ipaddress.ip_network("10.0.0.0/8")
other_vpc = ipaddress.ip_network("172.16.0.0/16")
print("overlaps office LAN:", vpc.overlaps(office))      # True  -> pick another range
print("overlaps other VPC: ", vpc.overlaps(other_vpc))   # False -> safe to peer
```
Leaving gaps (10.0.0.x public, 10.0.10.x app, 10.0.20.x db) makes room to add more
subnets of each tier later.

Typical traffic flow: internet → load balancer (public subnet) → app servers
(private subnet) → database (private subnet), with outbound calls from the app
going through the NAT gateway.

## Takeaway
Pick a non-overlapping private CIDR, split it into public and private subnets across
two or more zones, keep apps and databases private, and use a NAT gateway for
outbound-only internet access.
