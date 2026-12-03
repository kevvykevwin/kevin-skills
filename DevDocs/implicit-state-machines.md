# State machines in kevin-skills

Reviewed 2026-11-27 in the primary checkout, branch `codex/random-bug-hunter-profile-doc-type`, HEAD `e0957273d81fbd6a7727a3550a2cd50cd944a8cb`. Describes the working-tree source at review time; local edits may differ from HEAD. These are documentation models, not runtime changes or test results.

## Debate runner

The CLI has an implicit bounded-round machine over current specification, round number, responses, optional saved session and cost tracker.

| From | Event/guard | To |
|---|---|---|
| Ready round | Round budget remains | Increment round, checkpoint input, request critiques |
| Responses received | Every response is an error | Abort process with failure |
| Responses received | All non-error responses agree | Consensus; stop loop |
| Responses received | No consensus and a revised spec exists | Replace current specification; next round |
| Responses received | No revised spec | Use first available valid response spec, if any; next round |
| Continuing | Session enabled | Save spec, round and history |
| Budget exhausted | Loop ends without break | Report no consensus, still output final specification |

[Runner](../adversarial-spec/scripts/debate.py#L118), [decision branches](../adversarial-spec/scripts/debate.py#L147). Consensus is among non-error responses, so it does not prove every configured model agreed. The consensus break occurs before the per-round session update block. Final specification output is not itself evidence of consensus. The repository's other skills and external host workflows are not one shared runtime machine.

## Review boundary

Coverage is the source-linked lifecycles above. Other modules may contain additional machines; this is not a proof that every possible transition or race has been enumerated. No live services or test suites were run for this documentation review.
