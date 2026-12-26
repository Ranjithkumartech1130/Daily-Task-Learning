# Block, File and Object Storage: Which One When?

**Date:** 2026-12-26 · **Category:** Cloud

## What it is
Cloud providers offer three basic kinds of storage, each with a different interface:

| Type | Interface | AWS example | Azure / GCP equivalents | Think of it as |
|---|---|---|---|---|
| **Block** | A raw disk attached to one VM; you put a filesystem on it | EBS volume | Managed Disks / Persistent Disk | A hard drive plugged into one server |
| **File** | A shared filesystem over the network (NFS/SMB) | EFS (NFS), FSx | Azure Files / Filestore | A shared network drive |
| **Object** | Whole files ("objects") stored by key over an HTTP API | S3 | Blob Storage / Cloud Storage | An infinite bucket of files with URLs |

## Why it matters
- Picking the wrong type is a common and expensive design mistake: a database on object
  storage won't work, and storing terabytes of user uploads on VM disks is costly and fragile.
- Each type scales, fails and is priced differently, which shapes your architecture.

## Key points
**Block storage**
- Lowest latency; supports random reads/writes inside a file, which databases need.
- Usually attached to **one instance at a time** and lives in **one availability zone**.
- You provision a size (and sometimes performance) up front and pay for it even if empty.
- Back it up with **snapshots**.

**File storage**
- Many servers mount the **same** directory at once, with normal file and folder semantics.
- Good for shared content, legacy apps expecting a POSIX filesystem, and ML datasets read
  by several workers.
- Higher latency than block; managed services grow and shrink automatically.

**Object storage**
- Accessed with HTTP calls (`PUT`/`GET` an object by key), not mounted like a disk.
  You replace a whole object; you can't edit bytes in the middle.
- Practically unlimited, cheapest per GB, highly durable (S3 is designed for 11 nines of
  durability), with storage classes and lifecycle rules (see the lifecycle note).
- The default for uploads, backups, logs, static website assets and data lakes (Parquet).

## Example: a typical web app
- **PostgreSQL** on a VM → **block** volume (needs fast random I/O). Daily snapshots.
- **User profile pictures** → **object** storage, served via a CDN, uploaded with presigned
  URLs (see the presigned URL note).
- **Three app servers** that must share a folder of generated reports → **file** storage
  mounted on each.

```bash
# Block: create a 20 GiB gp3 volume and attach it (then mkfs + mount inside the VM)
aws ec2 create-volume --size 20 --volume-type gp3 --availability-zone ap-south-1a
aws ec2 attach-volume --volume-id vol-0abc123 --instance-id i-0def456 --device /dev/sdf

# Object: copy files in and list them; no mounting involved
aws s3 cp report.pdf s3://my-app-uploads/reports/2026/report.pdf
aws s3 ls s3://my-app-uploads/reports/2026/

# File: mount the same EFS filesystem on every app server (needs amazon-efs-utils)
sudo mount -t efs fs-0123abcd:/ /mnt/shared
```

## Takeaway
Databases and OS disks → block. Shared folders across servers → file. Everything else,
especially large amounts of files and backups → object. When unsure, start with object
storage; it is the cheapest and most durable.
