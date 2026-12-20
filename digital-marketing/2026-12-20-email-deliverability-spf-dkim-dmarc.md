# Email Deliverability Basics: SPF, DKIM and DMARC

**Date:** 2026-12-20 · **Category:** Digital Marketing

## What it is
Three DNS-based standards that prove an email really comes from your domain:
- **SPF** (Sender Policy Framework): a TXT record listing which servers may send mail for
  your domain.
- **DKIM** (DomainKeys Identified Mail): your mail server signs each message with a
  private key; receivers check it with the public key published in your DNS.
- **DMARC**: a policy record that tells receivers what to do when a message fails SPF and
  DKIM *alignment* (`none`, `quarantine` or `reject`) and where to send reports.

## Why it matters
A great email campaign is worthless if it lands in spam. Mailbox providers now require
authentication. Google's sender guidelines (checked today) say:
- **All senders to Gmail:** SPF or DKIM, valid forward and reverse DNS (PTR), TLS, and a
  spam rate in Postmaster Tools below 0.3%.
- **Bulk senders (more than 5,000 messages a day to Gmail accounts):** SPF *and* DKIM, a
  DMARC record (policy `p=none` is accepted), the From: domain aligned with the SPF or DKIM
  domain, and one-click unsubscribe plus a visible unsubscribe link in marketing mail.
  Google advises staying below 0.1% spam rate and never reaching 0.3%.
- DKIM keys should be at least 1024 bits; 2048 is recommended.

## Key points
- **Alignment** is the core DMARC idea: the domain in the visible From: header must match
  the domain that passed SPF (the envelope sender) or DKIM (the `d=` in the signature).
- SPF allows at most 10 DNS lookups (each `include:` counts), so don't stack too many tools.
- Keep only **one** SPF record per domain; two records make SPF fail.
- Roll out DMARC gradually: start with `p=none` and reports, fix every legit sender you
  find (CRM, helpdesk, newsletter tool), then move to `quarantine` and later `reject`.
- Many teams send marketing mail from a subdomain (e.g. `news.example.com`) so its
  reputation is separate from staff email.
- Authentication gets you *considered*; engagement, list hygiene and low complaints decide
  inbox vs. spam.

## Example
DNS TXT records for `example.com` using a hypothetical email provider:
```
; SPF: our own mail servers plus the newsletter provider, everything else fails
example.com.                      TXT "v=spf1 include:_spf.mailprovider.example ~all"

; DKIM: public key published under the selector "s1"
s1._domainkey.example.com.        TXT "v=DKIM1; k=rsa; p=MIIBIjANBgkqh...IDAQAB"

; DMARC: monitor first, send aggregate reports to an inbox
_dmarc.example.com.               TXT "v=DMARC1; p=none; rua=mailto:dmarc@example.com"
```
Check what is published:
```bash
dig +short TXT example.com | grep spf1
dig +short TXT s1._domainkey.example.com
dig +short TXT _dmarc.example.com
```
In Gmail, "Show original" on a received message shows `SPF: PASS`, `DKIM: PASS` and
`DMARC: PASS` when everything is set up correctly.

## Takeaway
Publish one SPF record, turn on DKIM signing in every tool that sends as you, add DMARC at
`p=none`, read the reports, then tighten the policy. Pair it with clean lists, easy
unsubscribe and low complaint rates.
