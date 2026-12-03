# AGENTS.md — vault-brain

Rules for any AI working in this repo (Codex, ChatGPT, Claude, others).

## This repo
This is a **public, sanitized export** of a live n8n system (Vault Brain). The real workflows run on Sel's n8n; editing this repo changes nothing live.

- Keep it sanitized: no credential IDs, webhook URLs, chat IDs, private note contents or hostnames.
- The live system's notes and status are in `sel-ai-logs` (`projects/vault-brain/STATUS.md`). Its `brain-state` branch belongs to the Vault Brain worker only; never write there.
- When the live workflow changes and Sel wants the showcase updated, re-export, re-sanitize and update the README in the same commit.

## Rules for every repo
- **Branch:** work on `main`. `git pull --rebase origin main`, commit, `git push origin main`. No side branches or pull requests unless Sel asks. Never force-push.
- **Never commit secrets** (API keys, tokens, passwords, webhook URLs with keys, cookies). Write `[REDACTED]` and say where the real value lives.
- **Plan first:** when Sel asks for a change or a better option, describe the plan or options and wait for her OK before building.
- **Only facts Sel stated.** Never add claims about Sel, her clients or her businesses that her notes don't say.
- **Live systems need Sel's explicit yes:** no live n8n/Make edits, deploys, publishing or paid API calls without it.
- **Logs:** record notable work in the `sel-ai-logs` repo (read its AGENTS.md / CLAUDE.md and START-HERE.md).
