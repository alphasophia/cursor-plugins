# Alpha Sophia (Cursor plugin)

Alpha Sophia is a database of every US healthcare provider (HCP), healthcare organization (HCO) and site of care, with rich attributes: procedures (CPT/HCPCS), diagnoses (ICD-10 and CCSR), provider taxonomy/specialty, location, affiliations, prescriptions, open payments, education, publications and clinical trials. Users use it for targeting (building lists of the right providers) and market sizing.

This plugin bundles two things so you don't have to wire up MCP by hand:

- **MCP server** — the `alpha-sophia` tools (`resolve_entity`, and
  `search` / `count` / `market_size` for providers and sites of care, plus
  `search` / `count` for clinical trials, investigators, publications, and
  authors), served over remote HTTP at `https://api.alphasophia.com/v1/mcp`.
- **Skill** — the playbook (resolve-before-filter rules, providers vs sites of
  care, the filter DSL, worked examples) so the agent uses the tools like the
  in-app assistant.

## Install

1. Open the **marketplace panel** in Cursor.
2. Add the team marketplace from [`alphasophia/cursor-plugins`](https://github.com/alphasophia/cursor-plugins).
3. Install the `alpha-sophia` plugin.

Or install from the [Cursor Marketplace](https://cursor.com/marketplace) once
published.

## Authentication

The bundled MCP server uses OAuth: the first time the agent calls a tool, Cursor
prompts you to sign in with your Alpha Sophia account and approve access. No API
key or environment variable is required.

Your organization must have the API and Agent modules enabled, an active
subscription, and agent token balance.

## Usage

Just ask in natural language — the Skill is applied automatically when relevant:

- "How many cardiologists are in California?"
- "Find hospitals in Texas that perform knee replacements, ranked by volume."
- "Top authors publishing on CAR-T therapy."

You can also invoke the Skill explicitly with `/alpha-sophia` in chat.

---

Generated from the Alpha Sophia monorepo — do not edit by hand.
