---

## Known issue: Duplicated pipeline

The workflow JSON contains **two complete, functionally identical copies**
of the entire pipeline (nodes suffixed with `1`, e.g. `Read Processed Log1`,
`Evaluate & Write Headline1`), each using slightly different credentials.
This looks like an accidental duplication (likely from copy-pasting nodes)
rather than an intentional design.

**Effects:**
- The pipeline runs **twice** every 6 hours.
- API costs (Tavily, Gemini, HCTI) are effectively **doubled**.
- Two separate approval emails may be sent for the same figure.

**Recommended fix:** Delete one full copy of the duplicated branch and
consolidate credentials, or intentionally repurpose the second branch for a
different topic (see below).

---

## Requirements / Credentials

| Service | Purpose | Credential type |
|---|---|---|
| Google Sheets | Source list + processed/audit log | OAuth2 |
| Tavily API | News search + image search | HTTP Header Auth |
| Google Gemini | Headline writing + image-identity verification (vision) | Google PaLM/Gemini API |
| HCTI (htmlcsstoimage.com) | Renders the branded image | HTTP Basic Auth |
| Gmail | Sends approval request emails | OAuth2 |
| Slack | Delivers the final approved image | OAuth2 |

---

## Google Sheet structure

**Tab: `PoliticalFigures`**
| figure |
|---|
| Name of person to track |

**Tab: `ProcessedLog`**
| figure | status | reason | headline | timestamp |
|---|---|---|---|---|
| — | `skipped` / `image_mismatch` / `rejected` / `published` | — | — | ISO timestamp |

---

## Can the "political news" content be swapped for something else?

Yes, with caveats. The pipeline is generic — the code nodes only ever
reference a column called `figure`, and no AI prompt hard-codes "political."

**Works well if:**
- New entries are still **named entities** with a findable "official photo"
  (e.g. celebrities, athletes, companies, brands).
- The sheet column is still named exactly `figure` (code nodes reference
  `$json.figure` directly — renaming it will break the workflow).

**Breaks down if:**
- New entries are **abstract topics** (e.g. "climate change," "recipes,"
  "stock market") — there's no "official photo" to search for or verify,
  so the image-verification step will fail almost every time and most
  items will end up logged as `image_mismatch`.
- The "newsworthy and not a duplicate" evaluation prompt and the
  "punchy headline" tone are tuned for public-figure news and would need
  rewording for other content types.

**To repurpose this workflow for a new topic**, at minimum edit:
1. The `PoliticalFigures` sheet/tab (rename and repopulate with new entities).
2. The prompt text in `Evaluate & Write Headline` (remove the political framing).
3. The prompt text in `Verify Image Identity` if the new entities don't have canonical photos.
4. The Slack channel / branding template in `Compose Branded Image`, if desired.

---

## Status
`active: false` — the workflow is currently **disabled** in n8n and must be
manually activated to run on schedule.
