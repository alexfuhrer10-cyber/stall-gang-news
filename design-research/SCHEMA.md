# Schema

`data/entries.json` is the archive of source notes. It is an object with `meta` and `entries`.

`data/methods.json` is the practical working set. It is an object with `meta` and `methods`. A method is copied from existing entries. It does not add a step the cited entries do not contain.

## meta

| Field | Type | Meaning |
| --- | --- | --- |
| `schema_version` | number | Currently `2`. Version 2 adds `creator`, `evidence`, and `kind` on each entry, plus `creators` and `catalog_count` on meta. |
| `title` | string | Dataset title. |
| `creator` | object | The original Charles Liu source. Kept so older readers still find it. |
| `creators` | array | Every creator in this scan: `handle`, `name`, `instagram`, `tiktok`. `tiktok` is null when no matching public catalog was listed. |
| `scanned_on` | string | ISO date of the scan. |
| `entry_count` | number | Must equal `entries.length`. |
| `video_count` | number | Number of videos in `data/videos.json`, the Charles Liu catalog. |
| `catalog_count` | number | Number of videos in `data/catalog.json`. |
| `design_window_start` | string | First date treated as the Charles Liu design series. |
| `canonical_file` | string | Path of the source of truth. |
| `notes` | string[] | Coverage limits. |

## entries[]

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Stable id, `e001` and up. Never reuse an id. |
| `name` | string | Short label for search and citation. |
| `detail` | string | What the video says, including credits and claim limits. |
| `category` | string | One of the categories below. |
| `date` | string | Video date, `YYYY-MM-DD`, or a range when one entry covers a series. |
| `source_url` | string | URL of the video the entry came from. |
| `creator` | string | Creator handle, or `multiple` for an extrapolation. |
| `evidence` | string | `prior-scan`, `watched`, `caption`, `transcript`, `read`, or `extrapolated`. `read` means a public page, thread, or article was read, and the video itself was not watched. |
| `kind` | string | `source` or `extrapolation`. |

## Categories

- `Layout`
- `Type`
- `Color`
- `Motion`
- `Components`
- `Terms`
- `AI tells`
- `Effects`
- `Aesthetics`
- `Fonts`
- `Tools`
- `Psychology`
- `Research`
- `Workflow`
- `Content`
- `Claims`

## methods[]

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Stable method id, `m001` and up. |
| `name` | string | Short label. |
| `do` | string | The first actionable sentence, copied from the source entry. |
| `build` | string | The line a builder follows. Copied from a sentence already in `detail`. When `do` is a citation, this is the rule inside that sentence. |
| `check` | string | A sentence already in `detail` that says what fails, what never to do, or what to check. Empty when the detail has no such sentence. |
| `detail` | string | The source entry detail, unchanged. |
| `use` | string | `apply`, `define`, `resource`, or `check`. |
| `job` | string | The task a reader is trying to do. |
| `category` | string | The source entry category. |
| `evidence` | string | Copied from the source entry. |
| `creator` | string | Copied from the source entry. |
| `date` | string | Copied from the source entry. |
| `source_url` | string | Copied from the source entry. |
| `entry_ids` | string[] | The source entry, plus any entry ids named in its detail. |
| `supersedes` | string[] | Older entry ids replaced by a watched note. Those older notes stay in the archive. |
| `limit` | string | What the evidence does and does not prove. |
| `disagrees_with` | string[] | Other method ids whose notes already record a disagreement with this method. Empty when this method records none. The link does not pick a winner. A link points at the method whose source entry the disagreement names. When a watched method restates that entry and includes the entry id, the link can name that watched method too. |
| `records_disagreement` | boolean | True when this method's detail already keeps two figures, colours, steps, or bans, including a note that says they disagree or that both stay. Also true on the other method named by that link. A rule that says which side wins is not a kept disagreement. |

A methods file includes `watched`, `read`, `prior-scan`, and `extrapolated` notes. Caption and transcript notes stay in the archive until a later pass watches or fully reads the source. When a watched note upgrades an older note, the method uses the watched note.

## videos[]

`data/videos.json` is the Charles Liu TikTok catalog. It has `meta.video_count` and `videos`.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | TikTok video id. |
| `date` | string | Upload date, `YYYY-MM-DD`. |
| `duration_seconds` | number | Length. |
| `views` | number or null | View count at scan time. |
| `likes` | number or null | Like count at scan time. |
| `comments` | number or null | Comment count at scan time. |
| `saves` | number or null | Save count at scan time. |
| `url` | string | TikTok URL. |
| `description` | string | Public caption. |
| `has_transcript` | boolean | Whether an English transcript was available. |
| `in_design_window` | boolean | True when `date` is on or after `2026-11-01`. |

## catalog[]

`data/catalog.json` lists the wider scan. Each video has `id`, `creator`, `platform`, `date`, `duration_seconds`, `views`, `likes`, `comments`, `url`, `description`, `has_transcript`, and `watched`.

`meta.coverage` records whether a creator's catalog was listed, excluded, or limited to the linked post.
