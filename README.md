# Content Engine Vault

This is the data vault for a content engine. It's an [Obsidian](https://obsidian.md) vault, stored in Git, that holds everything the engine works with: ideas, sources, plans, scripts, and the settings that shape them.

An automated engine reads and writes the notes here, and a person approves the results. The engine handles the repetitive work (gathering sources, generating ideas, drafting plans and scripts). Nothing moves forward until it's approved in the vault.

## How it works

1. **Pull.** Every engine run first pulls the latest version of this vault from GitHub.
2. **Process.** The engine reads new inputs (links, creators, news) and the approvals you've set, then writes new or updated notes.
3. **Push.** Every run with `--apply` commits and pushes what it changed to this repo.

To review and approve, open the vault in Obsidian, start at **`Home.md`**, and change a property on the note.

## Vault structure

| Folder | Purpose |
|---|---|
| `Engine/` | Configuration: **Engine Settings**, **Brand Profile**, and **Brand Voice & Style Guide** |
| `Raw Content/` | Inbox of source links (videos, posts, articles) waiting to be processed |
| `Content Creators/` | Creators and channels the engine scans for new material |
| `News Candidates/` | News items the engine found, waiting for approval |
| `Idea Bank/` | Content ideas waiting to be approved and assigned to slots |
| `Content Plan/` | Scheduled pieces, with an approval queue and a calendar view |
| `Scripts/` | Content cards, each with draft variations to choose from or revise |
| `Hook Library/` | Reusable opening hooks |
| `CTA Bank/` | Reusable calls to action |
| `Weekly Plans/` | Weekly plan summaries |
| `Run Log/` | A record of each engine run |

Each folder has a `.base` file (an Obsidian Bases database view). `Home.md` embeds these views to make a single dashboard.

## Common tasks

### Add a link to process

Create a note in `Raw Content/` with these properties:

```yaml
Title: Example source title
Video URL: https://example.com/post/abc123
Status: New
Priority: Must-Do
```

Then run `cli.py add-url --from-notion --apply`, or wait for the next scheduled run. To skip the note, run `cli.py add-url <url> --must-do --apply`.

### Add a creator to scan

Create a note in `Content Creators/`:

```yaml
Name: Creator Name
Platforms: [YouTube]
Profile URL: https://www.youtube.com/@handle
State: Active
```

### Approve things

| Where | Set |
|---|---|
| Idea Bank | `Status` → Approved |
| Content Plan | `Approval` → Approved / Postponed / Rejected |
| Scripts (cards) | `Chosen variation` → A or B; or set `Feedback` and `Status` → Needs revision |
| News Candidates | `Approval` → Approved |

## Don't edit

- The `engine_id` property. It's hidden, and the engine uses it to match notes to its own records.
- The **"Engine data"** block on a content card.

Property names must match what the engine expects. When in doubt, copy an existing note and change its values.

## Requirements

- [Obsidian](https://obsidian.md) with the core **Bases** plugin turned on, to see the database views
- The content engine itself (`cli.py`), which lives in a separate repo and is set up to pull from and push to this one
