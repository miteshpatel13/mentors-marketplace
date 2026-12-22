# Mentors Marketplace

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins/host-marketplace) — the catalog that lists Mentor plugins. It does not contain plugin source; each entry in `.claude-plugin/marketplace.json` points at the plugin's own repository, and Claude Code fetches the plugin from there at install time.

| Plugin | Source | Description |
|---|---|---|
| `engineering-mentor` | [miteshpatel13/engineering-mentor](https://github.com/miteshpatel13/engineering-mentor) | Technology-independent engineering governance: standards, review skills, agents, SOPs, security, testing, architecture, and development governance. Works standalone; consults stack specialists such as node-mentor when installed. |
| `node-mentor` | [miteshpatel13/node-mentor](https://github.com/miteshpatel13/node-mentor) | Node.js + TypeScript expertise for Express and NestJS: the complete official NestJS docs (v12 and v11, pinned and searchable), NestJS skills for architecture, security, TypeORM/MySQL, Redis/BullMQ, real-time, production and LLM features (gateway, tool permissions, spending allowance), lint/format and typecheck/test hooks, destructive-command guards, and a quality gate. Works standalone; complements engineering-mentor. |
| `python-ai-ml-mentor` | [miteshpatel13/python-ai-ml-mentor](https://github.com/miteshpatel13/python-ai-ml-mentor) | Python and AI/ML mentor: a nine-level curriculum from Python fundamentals to production AI engineering, eight specialist agents (architect, tutor, data scientist, ML, deep learning, GenAI, MLOps, AI code reviewer), skills for FastAPI, NumPy/pandas, statistics, scikit-learn, PyTorch, transformers, RAG, fine-tuning, agents and MCP, MLOps and AI security, ML/GenAI quality governance, a secrets guard and Ruff hooks. Works standalone; complements engineering-mentor. |

## Install

In a Claude Code session:

```text
/plugin marketplace add miteshpatel13/mentors-marketplace
/plugin install engineering-mentor@mentors-marketplace
/plugin install node-mentor@mentors-marketplace     # optional, for Node.js/TypeScript services
/plugin install python-ai-ml-mentor@mentors-marketplace   # optional, for Python, data science and AI/ML
```

The plugins are independent: install any one alone, or any combination. Together, Engineering Mentor supplies engineering governance and reviews, Node Mentor supplies Node.js/NestJS implementation expertise, and Python AI/ML Mentor supplies Python, data science, ML and GenAI expertise plus a learning curriculum. Since node-mentor 0.4.0, installing node-mentor no longer installs engineering-mentor automatically.

Or from a shell:

```bash
claude plugin marketplace add miteshpatel13/mentors-marketplace
claude plugin install engineering-mentor@mentors-marketplace
claude plugin install node-mentor@mentors-marketplace
claude plugin install python-ai-ml-mentor@mentors-marketplace
```

Machines without a GitHub SSH key can set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` so the clone uses HTTPS.

## Updates

A plugin's `version` in its own `.claude-plugin/plugin.json` decides when users receive a new copy — releases happen in the plugin repository, not here. Users pull them with:

```bash
claude plugin marketplace update mentors-marketplace
claude plugin update engineering-mentor@mentors-marketplace
claude plugin update node-mentor@mentors-marketplace
claude plugin update python-ai-ml-mentor@mentors-marketplace
```

## Maintaining the catalog

Validate after every change to `marketplace.json`:

```bash
claude plugin validate . --strict
```
