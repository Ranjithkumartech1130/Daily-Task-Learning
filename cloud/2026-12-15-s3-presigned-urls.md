# Amazon S3 Presigned URLs

**Date:** 2026-12-15 · **Category:** Cloud

## What it is
A presigned URL is a normal S3 URL with a signature and expiry time added as query
parameters. Anyone who has the URL can perform **one specific action** (e.g. GET or
PUT a single object) until it expires, without needing AWS credentials and while the
bucket stays private.

## Why it matters
- Users can upload files (profile pictures, documents) **directly to S3** from the
  browser, so big files don't flow through your backend servers.
- You can share private files (invoices, reports) temporarily, without making the
  bucket or object public.

## Key points
- The URL is signed with the creator's credentials and can only do what the creator
  is allowed to do. Your backend generates it after checking the user is authorised.
- It is a **bearer token**: whoever holds the link can use it, so keep expiry short.
- Expiry limits (per AWS docs):
  - Up to **7 days** with Signature Version 4 via the CLI/SDKs and long-term IAM user keys.
  - With **temporary credentials** (IAM role, STS), the URL stops working when those
    credentials expire, even if you asked for a longer time.
  - From the S3 console: 1 minute to 12 hours.
- Revoking or deactivating the signing credentials also invalidates the URL.
- For uploads, the client must send exactly the signed headers (e.g. the same
  `Content-Type`), or S3 rejects the request with a signature error.
- Browser uploads also need a **CORS rule** on the bucket allowing your site's origin.

## Example: generate download and upload URLs with boto3
```python
import boto3
from botocore.config import Config

s3 = boto3.client("s3", region_name="ap-south-1",
                  config=Config(signature_version="s3v4"))

# Private download link valid for 15 minutes
download_url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "my-app-uploads", "Key": "reports/invoice-1042.pdf"},
    ExpiresIn=900,
)

# Upload link for one exact key, valid for 5 minutes
upload_url = s3.generate_presigned_url(
    "put_object",
    Params={"Bucket": "my-app-uploads", "Key": "avatars/user-42.png",
            "ContentType": "image/png"},
    ExpiresIn=300,
)
```
Using it from the client:
```bash
curl -X PUT -H "Content-Type: image/png" --upload-file avatar.png "$UPLOAD_URL"
curl -o invoice.pdf "$DOWNLOAD_URL"
```
The CLI also has a quick download version: `aws s3 presign s3://my-app-uploads/reports/invoice-1042.pdf --expires-in 900`.

## Takeaway
Presigned URLs give time-limited access to a single S3 object without opening the
bucket. Generate them server-side after an auth check, keep expiry short, choose
object keys on the server, and remember they can't outlive the signing credentials.
