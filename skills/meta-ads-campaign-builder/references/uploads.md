# Uploads

### Never link a Meta CDN image — host it

An ad image URL on `fbcdn.net` or `cdninstagram.com` (a creative's image or
thumbnail field) is signed: it expires (its `oe=` parameter) and often will
not load outside Facebook, so in a report, an answer, an email or a doc it
shows broken. Fetch the bytes now, while the link is fresh, and host them:
`prepare_upload(purpose="public_url", path="ad-<id>.jpg")` → POST
`content_base64` from code execution → use the permanent `asset_url` it
returns. For a Meta ad itself use `image_hash` (Mode B below).

### Pick the path by source

| Source | Path |
|---|---|
| Public https URL | **A** — `execute_action(action="facebook_ads.image_upload", account_id=<ref>, params={url})`; Porter downloads it server-side. Video: `facebook_ads.video_upload` with `params={file_url}` (`url` still works): Meta downloads it itself, any size up to its own limit. With `facebook_ads_build`, an image URL goes in `media.<key>.url` instead: the create uploads it. |
| File attached to the chat (`/mnt/user-data/uploads/…`, `/tmp/…`), local file, pasted base64 | **B** — `prepare_upload` + POST from code execution |
| Local video bigger than 30 MiB (`max_size_bytes`) | **C** — direct upload: `prepare_upload(size_bytes=…)` + PUT |

Never pass a sandbox path as `url` (Meta receives the literal string) and never put base64 inside
`params` (it floods the context and is rejected).

**Mode B**
1. `prepare_upload(purpose="action", action="facebook_ads.image_upload", account_id=<ref from list_accounts>)`
   → a one-time URL (10 min). The link carries the ad account; the body does not need it.
2. With your code-execution tool:

```python
import base64, json, urllib.request

PATH = "/mnt/user-data/uploads/banner.jpg"
URL = "<url from prepare_upload>"
b64 = base64.b64encode(open(PATH, "rb").read()).decode("ascii")
body = json.dumps(
    {
        "params": {
            "image_base64": b64,
            "filename": PATH.rsplit("/", 1)[-1],
            "mime": "image/jpeg",
        }
    }
).encode()
print(
    urllib.request.urlopen(
        urllib.request.Request(URL, body, {"Content-Type": "application/json"}),
        timeout=120,
    )
    .read()
    .decode()
)
```

   Video: `video_base64` + `video/mp4`. Customer CSV for `facebook_ads.customaudience_add_users`:
   `csv_base64`.
3. Image → `next(iter(res["images"].values()))["hash"]` as `image_hash`; video → `video_id`.

**Mode C — a video over 30 MiB** (`facebook_ads.video_upload`; `facebook_insights.video_upload` too)
1. `prepare_upload(purpose="action", action="facebook_ads.video_upload", account_id=<ref>,
   path=<the file's name, e.g. "spot.mp4">, size_bytes=<os.path.getsize(PATH)>)` → `upload_url` with
   `method: PUT` (1 h), `headers` and a `file_ref`. Video files only (and JPEG/PNG).
2. From code execution, PUT the raw bytes — no base64, no JSON, no Authorization header — with
   exactly the returned `headers` (they are signed: Content-Type and the size range):
   `curl -sS --fail -X PUT -H "Content-Type: video/mp4" -H "x-goog-content-length-range: 0,<size_bytes>"
   --upload-file "$PATH" "<upload_url>"`. HTTP 200 = stored; 400/403 = a header is missing or differs.
3. `execute_action(action="facebook_ads.video_upload", account_id=<ref>, params={"file_url":
   "<file_ref>", "name": "…"})` → `{id}` (the `video_id`). Meta downloads the file itself. Send
   exactly one source (`file_url`, `url` or `video_base64`); two are refused. A timeout or
   `upload_outcome_unknown` here does not mean it failed: check the account's videos before
   running it again, or Meta keeps two copies.

**Limits.** JPG / PNG only (WebP, AVIF, GIF → 1487411; on Imgix-style CDNs add `?fm=jpg`). Mode B
takes up to `max_size_bytes` (30 MiB); a bigger video goes by Mode C, up to 4 GB (Meta's limit for
an ad video). Mode C: 10 reservations per workspace per hour (`rate_limited` past that: wait, or
reuse a `file_ref`, valid 24 h); uploads are deleted after 7 days. Sizes: 1080×1080 feed,
1080×1350 portrait, 1080×1920 stories / reels.

**When it fails**
- HTTP 403 "Host not in allowlist" is your sandbox's egress proxy, not Porter. It never heals on
  retry: use Mode A with a public URL, or ask the user to allow the host (claude.ai Settings →
  Capabilities) and continue in a new chat. Mode C PUTs to `storage.googleapis.com`, a host some
  sandboxes block: then allow that host too, or compress the video below 30 MiB and use Mode B.
- `code: upload_outcome_unknown` (`written: unknown`): Meta answered 5xx but may have created the
  video. List the account's videos first — `facebook_ads.object_read` with `object_id=<act_ id>`,
  `fields="advideos.limit(10){id,title,created_time,status}"` — and upload again only if it is not there.
- `code: video_url_unfetchable`: Meta could not fetch the URL, and Porter could not upload it for
  Meta either (Porter retries a URL Meta cannot reach by uploading its bytes, up to 100 MiB; a share
  or preview page never works). Use Mode C with the file, or a direct-download URL.
- Anything else: retry with a different approach (curl instead of urllib; base64 without
  `data:` prefix or newlines; `mime` matching the extension; check the file exists; fresh
  `prepare_upload` if 10 minutes passed). After three different attempts, tell the user exactly
  what is missing.

`picture` on `facebook_ads.ad_create` references a hosted URL without uploading; prefer
`image_hash` for production ads.
