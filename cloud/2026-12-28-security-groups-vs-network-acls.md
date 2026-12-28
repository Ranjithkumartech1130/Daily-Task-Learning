# Security Groups vs. Network ACLs (AWS VPC Firewalls)

**Date:** 2026-12-28 · **Category:** Cloud

## What it is
An AWS VPC has two layers of built-in firewall:

- **Security group (SG)**: a firewall attached to a resource's network interface
  (an EC2 instance, an RDS database, a load balancer). It is **stateful**.
- **Network ACL (NACL)**: a firewall attached to a **subnet**, checking traffic that
  enters or leaves the subnet. It is **stateless**.

Other clouds have the same idea under different names (for example Azure Network
Security Groups, Google Cloud VPC firewall rules).

## Why it matters
- "I can't connect to my instance / database" is one of the most common cloud
  problems, and it is usually one of these two layers.
- Understanding stateful vs. stateless explains why some rules seem to "work one way only".
- Good SG design is a big part of least privilege on the network side (see the IAM
  and VPC notes).

## Key differences
| | Security group | Network ACL |
|---|---|---|
| Applies to | Network interface (instance, DB, ALB) | Whole subnet |
| State | **Stateful**: reply traffic is allowed automatically | **Stateless**: replies need their own rule |
| Rule types | Allow only | Allow **and** Deny |
| Evaluation | All rules considered together | Numbered rules, lowest number first; first match wins |
| Default | New SG: no inbound, all outbound | Default NACL allows all; a new custom NACL denies all |
| Can reference | Other security groups as a source | CIDR ranges only |

## Key points
- Most teams do almost everything with **security groups** and leave NACLs at the
  default "allow all". NACLs are useful for broad subnet-wide blocks, e.g. denying a
  known bad IP range.
- **Reference SGs instead of IPs**: "the database SG allows port 5432 from the app SG"
  keeps working as app instances come and go.
- Because NACLs are stateless, an inbound HTTPS rule is not enough: the outbound
  reply goes to the client's **ephemeral port** (a high port, typically 1024–65535),
  so you need an outbound rule for that range too.
- Never open SSH (22) or database ports to `0.0.0.0/0`. Use a bastion, AWS Systems
  Manager Session Manager or a VPN instead.

## Example: web tier and database tier with the AWS CLI
```bash
# ALB/web SG: HTTPS from anywhere
aws ec2 authorize-security-group-ingress \
  --group-id sg-web111 --protocol tcp --port 443 --cidr 0.0.0.0/0

# DB SG: PostgreSQL only from instances in the web SG (no IPs involved)
aws ec2 authorize-security-group-ingress \
  --group-id sg-db222 --protocol tcp --port 5432 --source-group sg-web111

# Custom NACL on the public subnet: allow HTTPS in...
aws ec2 create-network-acl-entry --network-acl-id acl-0abc --ingress \
  --rule-number 100 --protocol tcp --port-range From=443,To=443 \
  --cidr-block 0.0.0.0/0 --rule-action allow

# ...and, because NACLs are stateless, allow replies out to ephemeral ports
aws ec2 create-network-acl-entry --network-acl-id acl-0abc --egress \
  --rule-number 100 --protocol tcp --port-range From=1024,To=65535 \
  --cidr-block 0.0.0.0/0 --rule-action allow
```
Debugging order when a connection fails: route table → NACL (both directions) →
security group on the target → the app actually listening on that port.

## Takeaway
Security groups are stateful, per-resource and allow-only; NACLs are stateless,
per-subnet and ordered. Do your real access control with security groups that
reference each other, and keep NACLs simple.
