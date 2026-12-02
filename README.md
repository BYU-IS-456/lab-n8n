# IS 456 Lab: Workflow or agent? Learn n8n

Your repo for the n8n lab. The instructions are at **<https://www.is456.com/labs/n8n.html>**.

There is no code to install. `docker compose up` starts n8n on your own laptop. You build two workflows in it, export them, and save them here.

| File | What it is |
|---|---|
| `compose.yaml` | Starts n8n in Docker: `docker compose up`, then open <http://localhost:5678> |
| `observations.md` | Your answers |
| `workflows/triage-by-rules.json` | Your exported rules workflow, from Part 5 |
| `workflows/triage-by-agent.json` | Your exported agent workflow, from Part 5 |

The 20 invoice cases come from Lab 1's `cases/holdout.jsonl`. Your workflow fetches them from GitHub, so there is no copy here.

Submit by committing and pushing `observations.md` and the two files in `workflows/`. Your last push before the deadline is your submission.
