# InvoiceLeaf OpenClaw Skill

OpenClaw skill for operating InvoiceLeaf through the official `invoiceleaf` CLI.

## Description

This skill standardizes terminal workflows for InvoiceLeaf by guiding agents to:

- verify CLI and auth state
- run `--json` first commands for reliable machine-readable output
- inspect profile, spaces, organizations, documents, categories, and tags
- return concise summaries with relevant IDs for follow-up actions

## Keywords

- openclaw
- invoiceleaf
- invoiceleaf-cli
- cli
- skill
- automation
- accounting
- documents

## Contents

- `SKILL.md`: Skill definition, metadata, command patterns, and response rules.

## Requirements

- OpenClaw CLI
- InvoiceLeaf CLI binary: `invoiceleaf`

Install the InvoiceLeaf CLI:

```bash
npm install -g @invoiceleaf/cli
```

## Repository

- https://github.com/InvoiceLeaf/openclaw-skill
