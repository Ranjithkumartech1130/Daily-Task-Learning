# IAM and the Principle of Least Privilege

**Date:** 2026-12-13 · **Category:** Cloud

## What it is
**IAM (Identity and Access Management)** is the cloud service that decides *who*
can do *what* on *which* resource. Every major cloud has one (AWS IAM, Google
Cloud IAM, Azure RBAC). **Least privilege** means giving each identity only the
permissions it needs for its job, and nothing more.

## Why it matters
- Leaked access keys are one of the most common ways cloud accounts get breached.
  With least privilege, a leaked key for an upload script can't delete your database.
- Mistakes are contained too: a buggy job can only damage what it can reach.
- Clear, narrow permissions make audits and compliance reviews much easier.

## Key points (AWS terms, same ideas elsewhere)
- **Principal**: who is acting (a user, a role, a service).
- **Policy**: a JSON document listing `Effect` (Allow/Deny), `Action`, `Resource`
  and optional `Condition`.
- Everything is **denied by default**; an explicit `Deny` always beats an `Allow`.
- Prefer **roles** with short-lived credentials (e.g. an EC2 instance role or a
  CI job using OIDC) over long-lived access keys stored in files.
- Avoid wildcards like `"Action": "*"` or `"Resource": "*"` except during short experiments.
- Never use the root account for daily work; turn on MFA for human users.
- Review regularly: tools such as AWS IAM Access Analyzer can point out unused or overly broad permissions.

## Example: a policy for an app that uploads reports to one S3 folder
Too broad (common in tutorials):
```json
{ "Effect": "Allow", "Action": "s3:*", "Resource": "*" }
```
Least privilege:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "WriteAndReadReports",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::acme-reports/daily/*"
    },
    {
      "Sid": "ListOnlyReportsPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::acme-reports",
      "Condition": { "StringLike": { "s3:prefix": "daily/*" } }
    }
  ]
}
```
Note the two resource forms: object actions use `bucket/path/*`, while
`ListBucket` applies to the bucket ARN itself. (`"Version": "2012-10-17"` is the
policy language version, not a date you change.)

## Practical habits
1. Start with no permissions, run the app, and add only what the errors ask for.
2. One role per application or job, never a shared "admin" key.
3. Rotate or remove keys you no longer use.

## Takeaway
Ask "what is the smallest set of actions on the smallest set of resources this
needs?" for every identity. Narrow permissions turn a breach into an incident instead of a disaster.

## Common mistakes
- **Fixing "Access Denied" by adding `*`.** It makes the error go away and the risk
  permanent. Read the denied action and resource in the error (or CloudTrail) and add
  exactly that.
- **Mixing up bucket and object ARNs.** `s3:ListBucket` needs `arn:aws:s3:::bucket`,
  while `s3:GetObject`/`PutObject` need `arn:aws:s3:::bucket/*`. Using only one form gives
  confusing partial failures.
- **Committing access keys to Git.** Even in a private repo, keys get copied and leaked.
  Use roles, OIDC for CI, or a secrets manager, and rotate any key that was ever committed.
- **Forgetting that `iam:PassRole` is powerful.** Letting a user pass any role to EC2 or
  Lambda means they can run code with that role's permissions. Restrict `PassRole` to
  specific role ARNs.
- **Never cleaning up.** Old users, unused roles and keys nobody remembers are easy
  targets. Review last-used information and remove what isn't used.
