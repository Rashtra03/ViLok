# ViLok design documents

Everything in this folder is a **proposal** waiting for Sajid, except what [decisions.md](../decisions.md) records as approved (including the 0.3 wording and later arithmetic). What's decided lives only in [decisions.md](../decisions.md). What works today is in [specification.md](../specification.md) and the one-page [guide](../guide.md).

## Start here

1. [Decisions needed](decisions-needed.md): the 15 questions to answer first.
2. [Roadmap](language-roadmap.md): what belongs in version 1 and what waits.

## Documents

| Document | What it covers |
| --- | --- |
| [Isolated test blocks](assertions.md) | Candidate assertion suite with fresh test-local state |
| [Source spans](source-spans.md) | Isolated mapping from checker lines and checked instructions to exact source text |
| [Language consistency](language-consistency.md) | Where today's wording and earlier proposals disagree, and fixes |
| [Input sizes](input-limits.md) | Configurable budgets, UTF-8 and oversized answers |
| [Threat model](threat-model.md) | Assets, trust boundaries, enforced limits and path safety before file commands |
| [Arithmetic](arithmetic.md) | Approved operations, rounding, money and zero divisors |
| [Exact decimals](exact-decimals.md) | Experimental decimal module, options, measurements and open choices |
| [Data model](data-model.md) | Numbers, text, yes/no, lists, records |
| [Type inspection](type-inspection.md) | Candidate `type of` expressions and static type checks |
| [Bounded records](bounded-records.md) | Experimental internal record API, fixed and flexible layouts, resource limits |
| [Nested collections](nested-collections.md) | Typed immutable nested-value model and approved source path |
| [Matrix arithmetic](matrix-arithmetic.md) | Exact checked matrix calculations and transpose |
| [Fixed collections](fixed-collections-preview.md) | Approved array and rectangular matrix grammar |
| [Typed tables](table-source.md) | Approved table columns, ordered rows, checked cell reads and mutations |
| [Typed dictionaries](bounded-dictionaries.md) | Approved text-key lookup, checked updates and ordered key snapshots |
| [BigDecimal](big-decimal.md) | Approved separate bounded high-precision decimal kind |
| [High-precision Number compatibility](high-precision-number-compatibility.md) | Proposal-only compatibility plan and isolated prototype for Issue #204 |
| [Library extension 1.1.0](library-extension.md) | Eight `math`, `stats` and `text` library functions on with the pure library enabled; sixteen that repeat core wording behind an opt-in feature |
| [Library catalog 1.2.0](library-catalog-1-2.md) | Thirteen additional approved text, statistics and math calls with the pure library enabled; older aliases remain opt-in |
| [Program structure](program-structure.md) | Notes, tasks, private names, several files, add-ons |
| [Error handling](error-handling.md) | Message shape, `try` / `otherwise`, when to retry, and the candidate `try` implementation |
| [Structured failure](structured-failure.md) | Failure classes, `try`/`otherwise` semantics and the engine-integration path |
| [Closing steps](closing-steps.md) | Proposal for saving typed records before a run reaches its step limit |
| [Permission language](permission-language.md) | `allow` lines, approval screens, risky steps |
| [Read-only capability proof](read-only-capability-proof.md) | Strengthened policy, threat matrix, native Windows evidence, comparison and go/no-go criteria |
| [Text operations](text-operations.md) | Approved text operations plus proposed trim, replace, split, join and substring forms |
| [Control and membership](control-and-membership.md) | Proposed numeric ranges, `break`, `continue` and collection membership checks |
| [List data processing](data-processing.md) | Candidate derived-list expressions, numeric summaries and collection task inputs |
| [Control composition](control-composition.md) | Candidate repeat-while, constants, task composition and procedures |
| [Next language package](next-language-package.md) | Constants, ranges, lists of records, `repeat while`, optional values and modules |
| [Desktop apps](desktop-apps.md) | Windows, boxes, buttons, `when` |
| [Schedule interval merging](interval-merge.md) | Isolated half-open date/time interval union proposal |
| [Moving-window aggregates](moving-window-aggregates.md) | Bounded exact aggregates; three approved 1.2.0 qualified calls, separate proposed natural wording |
| [Exact histogram](exact-histogram.md) | Isolated exact counts between listed bin boundaries, with values outside them kept |
| [AI generation rules](ai-generation-rules.md) | Rules, common mistakes and evaluation tasks for AI-written ViLok |
| [Roadmap](language-roadmap.md) | Feature scores and build order |
| [Decisions needed](decisions-needed.md) | Questions and recorded outcomes |
| [Build plan for 0.3](build-0.3.md) | Exact grammar, rules, messages and tests if decisions 1 to 7 are approved |

Earlier work: [beginner review](../beginner-review.md) and [language proposals](../language-proposals.md). Where these documents differ, the newer one in this folder wins: `with` replaces the review's `show ... and ...`, and names may use `_`.

## Shared vocabulary

Every document uses these words. Each has one meaning.

| Word | Meaning |
| --- | --- |
| `set ... to` | Store a value (decided) |
| `is` | Check, only in conditions (decided) |
| `otherwise` | The other path, in `if` and `try` |
| `end ...` | Close a block (decided) |
| `with` | Join values into text |
| `of` | A part of a value: `count of`, `kind of`, `amount of` |
| `using` | Inputs to a task |
| `add` / `remove` | List items only |
| `allow` | A permission line, only at the top |
| `note` | A line ViLok skips |

## Checks done on this package

- Examples marked as current behavior were run on the 0.2.0 interpreter. Some later proposals now have candidate source implementations and tests; a passing candidate test does not make syntax approved.
- No proposal changes a decided rule. Where the decided sketch's wording is replaced (`the file`, `is a picture`), the sketch is itself marked "not final wording".
- Proposed features are never described as working.
