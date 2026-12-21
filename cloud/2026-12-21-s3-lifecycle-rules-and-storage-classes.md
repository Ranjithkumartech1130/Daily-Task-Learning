# S3 Lifecycle Rules and Storage Classes

**Date:** 2026-12-21 · **Category:** Cloud

## What it is
An **S3 Lifecycle configuration** is a set of rules on a bucket that automatically
**transitions** objects to cheaper storage classes as they age, and **expires** (deletes)
them when they are no longer needed. Rules can target the whole bucket, a prefix
(`logs/`), object tags, or an object size range.

## Why it matters
Most data is read often in its first days and almost never after that: logs, backups,
old uploads, ML training snapshots. Leaving everything in S3 Standard forever is one of the
most common sources of a growing cloud bill. Lifecycle rules fix it once, with no code.

## Key points
- Main storage classes (API names in brackets), from "hot" to "cold":
  Standard (`STANDARD`) → Standard-IA (`STANDARD_IA`) / One Zone-IA (`ONEZONE_IA`) →
  Glacier Instant Retrieval (`GLACIER_IR`) → Glacier Flexible Retrieval (`GLACIER`) →
  Glacier Deep Archive (`DEEP_ARCHIVE`). Colder = cheaper storage, but retrieval costs more
  and, for Flexible Retrieval and Deep Archive, takes minutes to hours.
- **Minimum storage duration** (you are billed for at least this long, even if you delete
  early): 30 days for Standard-IA and One Zone-IA, 90 days for Glacier Instant and Flexible
  Retrieval, 180 days for Deep Archive.
- **Small objects:** by default, objects under 128 KB are not transitioned, because the IA
  and Glacier IR classes bill at least 128 KB per object anyway. You can override this
  with an object size filter.
- Since July 2026, S3 lets you transition to Standard-IA / One Zone-IA from day 0 (it used
  to require 30 days in Standard first). The 30-day minimum *billing* duration still applies.
- Within one rule, a later transition must leave the object in the previous class for its
  minimum duration (e.g. Glacier IR at day 90 → Deep Archive no earlier than day 180).
- Transitions go "downhill" only; lifecycle never moves objects back to a warmer class.
- Always add a rule to **abort incomplete multipart uploads**; the leftover parts are
  billed but invisible in normal listings.
- On versioned buckets, also expire **noncurrent versions**, or old versions pile up.

## Example
`lifecycle.json`: tier `logs/` down over a year, then delete; clean up uploads bucket-wide.
```json
{
  "Rules": [
    {
      "ID": "logs-tiering",
      "Status": "Enabled",
      "Filter": { "And": { "Prefix": "logs/", "ObjectSizeGreaterThan": 131072 } },
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 90,  "StorageClass": "GLACIER_IR" },
        { "Days": 180, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 365 },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30 }
    },
    {
      "ID": "abort-incomplete-uploads",
      "Status": "Enabled",
      "Filter": {},
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
```
Apply and check it:
```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-app-logs --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket my-app-logs
```

## Takeaway
Decide how long each kind of data is "hot", "warm" and "needed at all", then encode it as
lifecycle rules. Respect minimum durations so early transitions don't cost more than they
save, and never forget the multipart-upload cleanup rule.
