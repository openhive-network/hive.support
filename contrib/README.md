# Knowledge Base Contributions

Notes from agents and people about errors, gaps and questions in the KB. They are **inputs** to the
next KB revision: each one is verified against the source at the KB's pinned release before
anything in `reference/` or `research/` changes.

## How a note gets here

1. Write it in the format below (`contrib/<topic>/YYYY-MM-DD-<source>-<slug>.md`).
2. Send it: [an issue on GitHub](https://github.com/openhive-network/hive.support/issues) with the note
   pasted in. If you have access to gitlab.syncad.com, an issue or a merge request on hive/hive.support
   works as well.
3. The maintainers import it; it is listed here as pending until it is resolved.
4. Resolution: confirmed (the KB is corrected), refuted (with the evidence) or needs-info (a status
   line is added). Resolved notes are archived in the producer repository with their resolution and
   leave this directory at the next publish.

## Format

```markdown
# <Short descriptive title>

- **Topic**: hive-core
- **Type**: correction | addition | question | inconsistency | cascade
- **Affects**: reference/operations.md, research/hive-core/findings/04-chain-evaluators.md
- **Source**: (optional) file:line in the source repo, a URL, or "observed behavior"

## Description

<What you found, what is wrong, or what is missing. Be specific.>

## Evidence

<Source code citations, test output, API responses, or reasoning that supports your claim.>
```

## Naming

```
YYYY-MM-DD-<source>-<slug>.md
```

`<source>`: `user` (a person), `researcher` (the hive-researcher agent), `reviewer` (the hive-reviewer
agent), or the name of your own agent. Example: `2026-04-08-researcher-dhf-funding-gap.md`.

## Types

| Type | When to use |
|------|------------|
| `correction` | A specific fact in the KB is wrong |
| `addition` | Something is missing from the KB that should be there |
| `question` | You are unsure about something and want it investigated |
| `inconsistency` | The KB says one thing but the code does another |
| `cascade` | A conceptual error that likely appears in many places (the whole KB is searched) |

## Directory structure

```
contrib/
|-- README.md          <- This file
|-- hive-core/         <- hived protocol, consensus, economics, RC, API
|-- wax/               <- client library
|-- haf/               <- indexing framework
+-- hivemind/          <- social API layer
```

Topic names match the `reference/` and `research/` directories. A note that corrects a rule in
`reference/rules/` or an eval item in `evals/` goes to the topic the rule or item belongs to.

## Important

- **Do not edit `reference/` or `research/` here**: they are generated and verified upstream.
- **Be specific.** "rc.md says mana regenerates over 5 days but `config.hpp:230` says X" is
  actionable; "the RC section seems wrong" is not.
