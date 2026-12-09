# Second-brain page: what this repo publishes and what the website must do

Status 2026-11-13: the publishing side is built (`nb publish`, `nb keys init`). The `my-portfolio` side is **not built**, and nothing is uploaded anywhere. This is the contract for that later change.

## Who can change what
Only you. The website has **no write path**: no form, no API route that accepts data, no database. Everything it shows arrives as signed static files made on your machine.

```mermaid
flowchart LR
  A[nb daily] --> B[(local SQLite)]
  B --> C[Curator: nb brief<br/>localhost only]
  C -->|Remove / rate| B
  B --> D[nb publish<br/>whitelist + sign]
  D --> E[4 files + 4 .sig]
  E -.->|later: upload with a token that exists only on your machine| F[hosted storage]
  F -.-> G[/reading page<br/>verifies, then renders/]
```

## The files (written to `data/out/public/`)
| File | Content |
|---|---|
| `good-reads.json`, `good-reads.xml` | The Good reads shelf, newest first, no date limit |
| `feed.json`, `feed.xml` | The curated daily list: only items you marked public, and never one already in Good reads |
| `<name>.sig` | Detached Ed25519 signature: base64 of the 64 raw bytes, over the file's exact bytes |

JSON Feed 1.1 plus three extension keys: `_schema` (now `1`), `_generated_at` (ISO time), `_count`. Each item: `id`, `url`, `external_url` (the original article), `title`, `content_text` (AI-written summary), `date_published`, `tags`, `authors[0].name` (source), `_ai_note` (label plus the "why it matters" line). Nothing else: no article text, notes, scores, decisions or keys.

## What the site must do before it shows anything
1. Fetch the file and its `.sig`; verify with the **public key** (`data/keys/public.raw.b64`, 32 bytes, base64; put it in a site environment variable). Any failure: keep showing the last verified snapshot, never the unverified file.
2. Reject `_schema` other than 1, and a `_generated_at` older than the snapshot already shown (stops a replay of an old file).
3. Render **text only**. Never inject the summary as HTML. Links: `https` only, `rel="noopener nofollow"`.
4. Label the summary and the note as AI-written (the `_ai_note.label` text).

## Rules enforced on this side
- **Hold:** a Good read added by the model is left out of the public files until it has been on the shelf 24 hours (`HOLD_HOURS`), so you can remove it first. One you added is public at once.
- **Veto:** an article you removed never returns, and the model cannot re-add it.
- **Skip beats everything:** a skipped article is in no public file.
- **Retention:** in automatic mode the daily list covers 7 days; the shelf is exempt.
- **Key:** `nb keys init` refuses to overwrite an existing key, because replacing it means re-keying the site. Keep `private.pem` secret and backed up outside the repo; `data/` is gitignored.
- The upload token (when upload is built) lives only in your local environment, never in `my-portfolio` or any public repo; the site gets read access only.

## Still open
The path (`/reading` or another name for the second-brain page), the attribution wording, where the files are hosted (the existing design in `website-feed.md` recommends Vercel Blob, read by the page with an hourly revalidate), and how to upload them.
