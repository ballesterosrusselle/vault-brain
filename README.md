# Vault Brain

**Ask your own notes a question on Telegram. Get an answer that cites the exact file and lines it came from.**

I log everything I build to a private Git repo of Markdown notes: hundreds of files across many projects. Search wasn't enough; I wanted to ask "what did we decide about X?" from my phone and trust the answer. Vault Brain does that, and every answer shows its sources so I can check it.

## How it works

```
Every hour (:20)  Evidence Indexer
  GitHub: latest commit ──► file tree ──► only files whose blob SHA changed
      ──► split each file into entries (one per ## / ### heading; long sections cut into 40-line parts)
      ──► Postgres: replace that file's entries, drop deleted files, save state

On a Telegram message  /ask
  question ──► keywords (stop words in English and Filipino removed; follow-ups reuse the last question's keywords)
           ──► Postgres full-text search, ranked ──► top excerpts
           ──► Claude Haiku answers from the excerpts only, citing path + lines
           ──► reply with links to the exact lines
  buttons: Good · Gap · Miss · Stale ──► logged, so I can see where it falls short
```

## Design choices worth noting

- **Answers only from evidence.** The model gets numbered excerpts and must answer from them, with citations. If the notes don't cover it, it says so.
- **Cheap by design.** The index is plain Postgres full-text search, with no embeddings or vector database to pay for. Only the answer step calls an AI model, capped at **$0.50 a day**; past the cap it falls back to search results only. The first 16 real questions cost about $0.017 in total.
- **Ranking tuned to real use.** A match on more of the question's words always wins. Status pages get a boost; long transcripts and the index file get less weight, so they don't drown out decisions.
- **Incremental indexing.** Only files whose Git blob SHA changed are re-read, so the hourly run stays fast. At launch it held 853 files as 8,235 entries.
- **Private.** Its own Telegram bot that answers one user only. The database has no public port.

The architecture was decided by having ChatGPT and Claude write blind proposals, debate them, and merge the result, which I then approved.

## What's in this repo

| Path | What it is |
|---|---|
| [`n8n/vault-brain-evidence-indexer.workflow.json`](n8n/vault-brain-evidence-indexer.workflow.json) | The hourly indexer, 12 nodes, including the Postgres schema |
| [`n8n/vault-brain-ask-telegram.workflow.json`](n8n/vault-brain-ask-telegram.workflow.json) | The Telegram /ask bot, 18 nodes |

Both are exports of the live workflows. Credential IDs, the n8n host, the Telegram chat ID and repo names were replaced with `YOUR_...` placeholders.

## Running your own copy

1. Run Postgres 16 where n8n can reach it (I use a small Docker container on the same VPS, no public port).
2. Import both workflows and connect the Postgres, GitHub, Telegram and Anthropic credentials.
3. Replace `YOUR_GITHUB_USER` / `YOUR_NOTES_REPO` with your notes repo and `YOUR_TELEGRAM_CHAT_ID` with your own Telegram user ID.
4. Run the indexer once by hand (the **Ensure Schema** node creates the tables), then message your bot.

## Stack

n8n (self-hosted on a Hostinger VPS) · PostgreSQL 16 full-text search · GitHub API · Claude Haiku via the Anthropic API · Telegram.

---

Built and run by **Sel Ballesteros**, automation and backend engineer. [selballesteros.com](https://selballesteros.com)
