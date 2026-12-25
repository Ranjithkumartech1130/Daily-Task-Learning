# TLS Handshake and Certificate Chains

**Date:** 2026-12-25 · **Category:** Cybersecurity

## What it is
**TLS** (Transport Layer Security) is the protocol behind the "S" in HTTPS. It gives a
connection three properties: **confidentiality** (traffic is encrypted), **integrity**
(tampering is detected) and **authentication** (you are really talking to `bank.com`).
Authentication relies on **certificates** issued by Certificate Authorities (CAs) and
linked together in a **chain of trust**.

## Why it matters
- Without it, anyone on the same Wi-Fi or network path can read or modify traffic,
  including passwords and session cookies.
- Many production incidents are certificate problems: expired certs, a missing
  intermediate certificate, or a name that doesn't match the hostname.

## How it works
**TLS 1.3 handshake (simplified, one round trip):**
1. **ClientHello:** supported cipher suites, a random value, and a key share
   (an ephemeral Diffie-Hellman public key). The SNI field tells the server which hostname
   the client wants.
2. **ServerHello:** the server picks parameters and sends its own key share. Both sides
   now compute the same shared secret; everything after this is encrypted.
3. The server sends its **certificate chain** and a **CertificateVerify** signature made
   with its private key, proving it owns the certificate.
4. Both send **Finished** messages, and application data (the HTTP request) flows.

Because keys are ephemeral, a stolen server key later can't decrypt recorded past
sessions (**forward secrecy**).

**Certificate chain:**
- **Leaf** cert for `www.example.com`, signed by an **intermediate CA**, signed by a
  **root CA**. Roots are pre-installed in the OS/browser trust store.
- The client checks every signature up to a trusted root, that the hostname matches the
  certificate's Subject Alternative Names (SAN), and that today is within the validity period.
- The **server must send the intermediates**. Browsers sometimes paper over a missing
  intermediate, but `curl`, mobile apps and other servers often fail with "unable to get
  local issuer certificate".

## Example
Inspect a live server's chain and certificate:
```bash
# show the chain the server sends (s: subject, i: issuer for each cert)
openssl s_client -connect github.com:443 -servername github.com -showcerts </dev/null

# negotiated protocol and cipher
openssl s_client -connect github.com:443 -servername github.com </dev/null 2>/dev/null \
  | grep -E "Protocol|Cipher"

# leaf cert details: names and expiry dates
openssl s_client -connect github.com:443 -servername github.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# quick verbose view from curl
curl -vI https://github.com 2>&1 | grep -E "SSL connection|subject|expire|issuer"
```
For a local dev cert, verify a chain file yourself:
```bash
openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem   # leaf.pem: OK
```

## Takeaway
TLS = ephemeral key exchange + a certificate chain that proves identity. When HTTPS
breaks, check three things first: expiry date, hostname vs. SAN, and whether the server
sends the full chain including intermediates. Automate renewal so expiry never surprises you.
