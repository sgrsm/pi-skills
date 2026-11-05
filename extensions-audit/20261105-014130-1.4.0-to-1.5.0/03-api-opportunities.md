# Pi 1.5.0: API opportunities

**No optional API work is urgent.** Cost provenance and injected shortcut hints are ready for routine adoption; output-cap and worker tuning can wait. [Overall triage](01-compatibility.md#at-a-glance).

**Audit:** 20261105-014130 CET (UTC+01:00); requested **1.4.0 → 1.5.0**, baseline confirmed by user; installed CLI and validation runtime **1.5.0**.  
**State:** `494802383f23dc35a1b70a739cd9ecb6e47a720d`, initially clean; offline/source assessment complete, verification gate red; category complete.

[Compatibility/validation](01-compatibility.md) · [Simplification/debt](02-simplification-and-debt.md)

| Capability / consumer | Recommendation, benefit and smallest adoption | Evidence / validation needed |
| --- | --- | --- |
| **A1: Provider-reported cost provenance** / [subagent usage](../../agent/extensions/subagent/usageAccounting.ts) | **Adopt now**, with next accounting change. Preserve `cost.totalFromProvider` through child/combined usage and distinguish billed from estimated totals. Small change; retaining unlabeled totals is simpler but loses provenance. | [Pi 1.5 contract](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/src/core/usage-totals.ts) combines with the all-parts rule. Scratch unit probe confirms local aggregation drops a true flag. High source/probe confidence; test all-reported, mixed, missing, nested/compaction and display cases before relying on billing labels. |
| **A2: Injected render-context hints** / [Git preview](../../agent/extensions/git-inspect/index.ts#L555) | **Adopt now**, before next renderer change. Pass `context.keyHint` into the preview instead of package-global `keyHint`. Low effort; makes configured shortcuts authoritative across loader copies. | [Pi 1.5 render contract](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/src/core/extensions/types.ts) supplies host-bound helpers. Source-supported opportunity, not a demonstrated current missing hint. Test injected custom binding, expansion and caching. |
| **A3: Explicit `pi.exec({maxBuffer})`** / Trash ZIP/UNZIP verification | **Defer** until archive-helper maintenance. A modest cap bounds noisy helper memory below the host's 256 MiB default; current quiet commands/timeouts/fail-closed checks make waiting reasonable. | Released [exec contract](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/src/core/exec.ts); source-only benefit. Measure normal output, then test truncated verification preserves originals. Do not indiscriminately cap/kill the direct Trash action. |

Retain the **1.4 worker-capacity deferral**: tune only after measured same-process queue latency warrants memory/concurrency cost; saturation remains untested. Classifier/Markdown metadata, package changelogs and updater features lack a useful local runtime consumer. Native rendering improvements need no adoption. New response metadata cannot unblock pre-request identity; custom-dialog status belongs to [D1](02-simplification-and-debt.md#custom-dialog-status-d1), and schema typing to [C1](01-compatibility.md#subagent-enum-typing-c1).
