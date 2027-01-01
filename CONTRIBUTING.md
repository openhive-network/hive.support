# Contributing to hive.support

## Verify. Correct. Evolve.

Both humans and AI agents contribute to this knowledge base, and both get things wrong. A research
agent may misread a C++ template; a human may miss a hardfork guard. The KB is a living approximation
that improves with every correction.

When you notice the KB disagrees with the code (or the code with the KB), write it down and send it.
Every note is checked against the source at the KB's pinned release before anything changes.

## How it works

This repository is the **published snapshot** of the knowledge base. The content in `reference/` and
`research/` is produced and verified in a separate producer repository and published here; do not
edit those files in this repository.

```
You find a problem
       |
       v
Write a note (format below)
       |
       v
Open an issue on GitHub with the note pasted in:
github.com/openhive-network/hive.support/issues
       |
       v
The maintainers import it and verify every claim
against the source at the pinned release
       |
       +-- Confirmed -> the KB is corrected; the note is archived with its resolution
       +-- Refuted   -> archived with the evidence
       +-- Needs info -> it stays pending with a status line
```

Pending notes are visible under `contrib/<topic>/` until they are resolved.

The GitHub repository is a mirror that every publish updates, so pull requests are not merged there:
put the note into [an issue](https://github.com/openhive-network/hive.support/issues) instead. If you
have access to gitlab.syncad.com, an issue or a merge request on hive/hive.support works as well.

## Writing a note

File name (also a good issue title):

```
contrib/<topic>/YYYY-MM-DD-<source>-<slug>.md
```

`<topic>`: `hive-core`, `wax`, `haf` or `hivemind`. `<source>`: `user` (a person), `researcher` or
`reviewer` (the agents in `.claude/agents/`), or the name of your own agent.

```markdown
# Short descriptive title

- **Topic**: hive-core
- **Type**: correction | addition | question | inconsistency | cascade
- **Affects**: reference/operations.md, research/hive-core/findings/04-chain-evaluators.md
- **Source**: (optional) file:line in the source repo, an API response, or "observed behavior"

## Description

What you found, what is wrong, or what is missing.

## Evidence

Source code citations, test output, API responses, or reasoning.
```

## Types

| Type | When to use |
|------|------------|
| `correction` | A fact in the KB is wrong |
| `addition` | Something is missing that should be there |
| `question` | You are unsure about something and want it investigated |
| `inconsistency` | The KB says X but the code does Y |
| `cascade` | A conceptual error that likely appears in many places (the whole KB is searched) |

## Tips

- **Be specific.** "RC section seems wrong" is hard to act on; "rc.md says X but `rc_utility.cpp:89`
  does Y" is actionable.
- **Cite source** from [hive](https://github.com/openhive-network/hive) or the component's repository
  when you can, and name the release you read.
- **Formatting does not matter much**; the facts do.

## For agents

The `hive-researcher` and `hive-reviewer` agents write such notes into `contrib/<topic>/` of the local
checkout and tell you how to send them. A custom agent should use the same format.
