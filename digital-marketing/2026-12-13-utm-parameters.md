# UTM Parameters for Campaign Tracking

**Date:** 2026-12-13 · **Category:** Digital Marketing

## What it is
UTM parameters are tags added to a URL so analytics tools (GA4, Matomo, etc.) know
**where a visitor came from** and **which campaign brought them**.

```
https://example.com/course?utm_source=linkedin&utm_medium=social&utm_campaign=dec_launch&utm_content=carousel_v2
```

## The five parameters
| Parameter | Answers | Example |
|---|---|---|
| `utm_source` | Which site/platform? | `linkedin`, `google`, `newsletter` |
| `utm_medium` | What type of channel? | `social`, `cpc`, `email`, `referral` |
| `utm_campaign` | Which campaign? | `dec_launch`, `black_friday_2026` |
| `utm_content` | Which ad/link variant? | `carousel_v2`, `header_button` |
| `utm_term` | Which paid keyword? | `mlops_course` |

`source`, `medium` and `campaign` are the essential three.

## Rules that keep data clean
- **Lowercase everything.** `LinkedIn` and `linkedin` show up as two different sources.
- **Use one naming convention** (e.g. underscores) and write it down in a shared sheet.
- **Match GA4's default channel groups**: use `email`, `cpc`, `social` so traffic
  lands in the right channel instead of "Unassigned".
- **Never tag internal links** on your own site. That starts a new session and erases the real source.

## Example: building links in Python
```python
from urllib.parse import urlencode

def utm(url, source, medium, campaign, content=None):
    params = {"utm_source": source, "utm_medium": medium, "utm_campaign": campaign}
    if content:
        params["utm_content"] = content
    return f"{url}?{urlencode(params)}"

print(utm("https://example.com/course", "linkedin", "social", "dec_launch", "carousel_v2"))
```

## Takeaway
If a link goes out in a campaign, tag it. Untagged traffic gets lumped under "direct" and you can't tell what worked.
