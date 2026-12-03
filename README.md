# Exasol Starter Kit · IT-Tage Demo

Demo materials from the Exasol booth at IT-Tage: one analytics database on your laptop that reaches all your data and is ready for AI.

## What's in this repository

| File | What it is |
| --- | --- |
| `Exasol Starter Kit Demo Playbook.pdf` | The full demo flow: what we showed, what we said, and the questions we asked the AI |
| `sales_orders.csv` | Sample sales data you can load into your own Exasol to try the demo yourself |

## Try it yourself in a few minutes

Install the Exasol Personal Local Starter Kit with one command. No cloud account and no license key needed.

**macOS / Linux / WSL**

```bash
curl https://www.exasol.com/install/starter-kit.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://www.exasol.com/install/starter-kit.ps1 | iex
```

Or let an AI coding agent do it. Paste this into Claude Code, Codex, or another coding agent:

```
Install the Exasol starter kit from https://github.com/exasol-labs/exasol-personal-local-starterkit
```

**Requirements:** 8 GB+ RAM, 20 GB free disk, Python 3.11+. On Windows, we recommend having Docker Desktop running.

## Load the sample data

Download `sales_orders.csv` from this repository, then load it:

```bash
exakit data-load ./sales_orders.csv
```

It becomes a table in the `STARTER_KIT` schema, ready to query.

## Ask your data

The installer connects the AI assistants it finds on your machine: Claude, Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, and Continue. Open one and ask in plain English, for example:

- Which account managers made the most profit selling Electronics to Enterprise customers, and which brands did those customers buy most?
- Which supplier's products bring in the most revenue from Gold and Platinum customers in Europe?
- Which loyalty tier has the highest profit margin, and which product category drives it in each region?
- Which brands lose the most revenue to returns, and which customer segment returns them most often?
- How has monthly revenue changed for each product category across regions this year?

Tip: add "Show me the SQL before you run it" to see exactly how each answer is produced.

The AI connects through a dedicated read-only login, so it can query your data but never change or delete anything.

## Learn more

- Starter kit: [github.com/exasol-labs/exasol-personal-local-starterkit](https://github.com/exasol-labs/exasol-personal-local-starterkit)
- Questions or feedback: plg.connect@exasol.com

## License

The contents of this repository are under the MIT license. The Exasol database installed by the starter kit is a separate product under Exasol's own license terms: free for personal use, but not open source.
