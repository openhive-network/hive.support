# Evals - does the KB actually make an agent more accurate?

A benchmark of questions a developer (or their coding agent) realistically asks about Hive,
each with a verified expected answer, the wrong answers people commonly give, and the KB and
source evidence behind the expected answer. The same model answers every question twice,
once from its own knowledge and once with this KB available, and a grader scores both. The
difference is the KB's measured value, and every miss is a work item for the KB.

| File | Items | Anchor |
|------|-------|--------|
| [hive-core.json](hive-core.json) | 41 protocol questions (14 held-out) | hived `1.28.11` |
| [wax.json](wax.json) | 28 client-library questions (17 held-out) | wax `2.1.0` |
| [haf.json](haf.json) | 27 indexing-framework questions (18 held-out) | HAF `1.28.11` |
| [hivemind.json](hivemind.json) | 22 social-API questions (10 held-out) | hivemind `1.28.11` |
| `results/` | one report per run (`YYYY-MM-DD-<model>.md`) | |

## Item schema

```json
{
  "topic": "hive-core",
  "anchor": {"version": "1.28.11", "sha": "523aafd5cd153c2a078a49df757f2387a2cad404"},
  "items": [
    {
      "id": "HC-E001",
      "kind": "trap | lookup | reasoning",
      "question": "the question as a developer would ask it",
      "expected": "the specific facts a correct answer must contain (1-3 sentences)",
      "forbidden": ["plausible wrong answer", "..."],
      "evidence": {
        "kb": ["reference/operations.md (vote_operation)", "research/hive-core/findings/04-chain-evaluators.md (vote_evaluator)"],
        "source": ["libraries/chain/hive_evaluator_social.cpp:622-625"]
      },
      "applies": "HF19+ (current HF28)",
      "origin": "where the item came from (contrib note, findings part, hub facts)",
      "leak_risk": "claude-md",
      "set": "held-out"
    }
  ]
}
```

- `kind`: `trap` = a common misconception (the forbidden answer is what most people say);
  `lookup` = a specific fact (limit, authority level, field, block number); `reasoning` =
  needs two facts combined.
- `forbidden`: an answer that asserts any of these fails even if it also contains the expected
  facts.
- `evidence.source` is the `file:line` at the topic's pinned commit, as cited by the KB; the
  maintainers' audits keep those citations honest, so eval ground truth is source code,
  not the KB's prose. A citation into another topic's tree starts with that topic's name and
  a space (`hive-core libraries/...`, `haf src/...`); `hive:` marks wax's bundled hive
  submodule.
- `leak_risk: "claude-md"` marks items whose one-line answer also appears in the repo's
  `CLAUDE.md` Key Facts. A baseline run inside this repository may see that file, so reports
  show results with and without these items.
- `set: "held-out"` marks items written from the source code by an agent that could not read the
  KB, so they also measure what the KB does not cover. Their `evidence.kb` lists KB files only
  where a maintainer confirmed the KB covers the item. Items without `set` were written from KB
  content (contrib corrections, rules, findings) and mostly measure whether an agent finds and
  uses what the KB says.
- Files are plain JSON (validate with `python3 -m json.tool evals/<topic>.json`), ASCII only.

## Running

The maintainers run the benchmark with a producer-side skill inside an interactive Claude Code
session with parallel subagents; reports go to `results/`. The procedure, so any agent framework
can replicate it:

1. **Baseline condition**: for each item, an agent with NO file, search or web tools answers
   the question from its own knowledge, in at most five sentences, stating uncertainty when
   unsure.
2. **KB condition**: the same model answers the same question with read-only access to a copy
   of this repository without `evals/` (so it cannot see the expected answers), consulting
   `CLAUDE.md`, `reference/` and `research/*/findings/`, and lists the files it used. Answers
   do not name files, so graders cannot tell the conditions apart.
3. **Grading**: two graders on different models each see the question, `expected`,
   `forbidden`, the source lines the item cites (at the pinned release) and the two answers
   labelled A/B in random order, and return per answer `pass` (contains the expected facts,
   asserts nothing forbidden or contradicting), `fail`, or `abstain` (says it does not know;
   counted separately because an honest "I don't know" beats a confident wrong answer). A
   grader flags an item as suspect when an answer contradicts `expected` but matches the
   source, or the source contradicts the item. Every disagreement between the graders and
   every suspect flag is settled by a maintainer reading the source.
4. **Report**: pass rate per condition, per topic, per kind and per set (written from the KB /
   held-out), with and without `leak_risk` items; grader agreement; the list of KB-condition
   non-passes, each triaged as a KB gap, a routing gap, a bad item or a grader error; KB-cited
   files that do not exist.

Both conditions use the same model. Reports name every model and the date. The maintainers run
the KB condition on the items a change touches before each KB merge request, and the full set
at every release re-anchor.

## Caveats

- Graders are LLMs; disagreements are resolved by a maintainer reading the cited source.
- Items written from the KB inherit its errors, so every item carries a source citation, the
  maintainers audit those citations at the pinned release, and graders see the cited lines.
  Held-out items come from the source directly.
- All models involved are Claude models; a grader from another vendor would make agreement a
  stronger signal.
- The benchmark measures "does the agent find and use verified knowledge", not model quality
  in general. Expect the baseline to move between model generations; the KB delta is the signal.

## Adding items

Every contrib correction, every reviewer finding and every "obvious once you know it" fact is
a candidate. Add it to the topic file with the next free id and a real citation; keep the
question as a developer would phrase it; make `expected` specific enough that a grader cannot
pass a vague answer.
