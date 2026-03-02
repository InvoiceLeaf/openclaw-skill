---
name: invoiceleaf-cli
description: Use InvoiceLeaf CLI to authenticate and query InvoiceLeaf data (profile, spaces, organizations, documents, categories, and tags). Trigger this skill when the user asks to inspect InvoiceLeaf account/workspace data from the terminal, debug CLI auth/config, or retrieve structured JSON output via CLI commands.
metadata: {"openclaw":{"emoji":"🧾","homepage":"https://github.com/InvoiceLeaf/invoiceleaf-cli","requires":{"bins":["invoiceleaf"]},"install":[{"id":"npm","kind":"node","package":"@invoiceleaf/cli","bins":["invoiceleaf"],"label":"Install InvoiceLeaf CLI"}]}}
---

# InvoiceLeaf CLI Skill

Use this skill to execute reliable InvoiceLeaf workflows through the `invoiceleaf` command.

## Operating Rules

- Prefer `--json` output for machine-readable steps and post-processing.
- Pass `--space <spaceId>` explicitly for space-scoped commands.
- Never print full credentials in responses; redact API keys/tokens to short prefixes.
- Fail fast on auth/setup errors and provide exact remediation commands.

## Workflow

1. Verify CLI availability:

```bash
invoiceleaf --help
```

2. Verify authentication:

```bash
invoiceleaf auth status --json
```

3. Resolve active space when needed:

- Use user-provided `spaceId` when available.
- Else use CLI default space config.
- Else list spaces and select one deterministically.

4. Execute target command with `--json` and summarize key fields.

## Command Reference

```bash
# Auth
invoiceleaf auth apikey --set <api_key>
invoiceleaf auth token --set <access_token>
invoiceleaf auth status --json

# Profile and org context
invoiceleaf profile show --json
invoiceleaf organizations list --json

# Spaces
invoiceleaf spaces list --json
invoiceleaf spaces show <space_id> --json

# Documents
invoiceleaf documents list --space <space_id> --json
invoiceleaf documents show <document_id> --space <space_id> --json

# Taxonomy
invoiceleaf categories list --space <space_id> --json
invoiceleaf tags list --space <space_id> --json

# Configuration
invoiceleaf config show --json
invoiceleaf config set defaultSpaceId <space_id>
```

## Response Format

- Include the command(s) run.
- Report concise results first.
- Include relevant IDs for follow-up commands.
- If empty results are returned, explicitly say so.
