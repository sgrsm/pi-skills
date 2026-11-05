# Pi 1.5.0: simplification and debt

**No immediate simplification is needed.** Custom-dialog status is newly host-unblocked; local integration and acceptance remain. Keep all extensions and the transaction queue. [Overall triage](01-compatibility.md#at-a-glance).

**Audit:** 20261105-014130 CET (UTC+01:00); requested **1.4.0 → 1.5.0**, baseline confirmed by user; installed CLI and validation runtime **1.5.0**.  
**State:** `494802383f23dc35a1b70a739cd9ecb6e47a720d`, initially clean; offline/source assessment complete, verification gate red; category complete.

[Compatibility/validation](01-compatibility.md) · [API opportunities](03-api-opportunities.md)

## Custom-dialog status (D1)

- **Impact/timing:** Low: Clarify and permissions custom-answer waits can appear as active work on an external status dashboard. **Can wait**, but integrate before relying on that distinction.
- **Evidence:** [Pi 1.5 custom UI](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/tui.md) adds `blocked:{kind,message}` for **inline** components; overlays ignore it. The host reports the visible stacked dialog. [Positive probes](01-compatibility.md#validation) pass display-only lifetime, independent waits, cancellation/failure and reload-shutdown controls in both modes. Current [Clarify](../../agent/extensions/clarify/index.ts) and [permissions](../../agent/extensions/permissions/index.ts) calls omit it. High confidence in host unblock, not local acceptance.
- **Recommendation:** Pass generic `question/Clarify` and `permission/Permission` metadata through [shared/dialogUi.ts](../../agent/extensions/shared/dialogUi.ts) only at user-waiting call sites. Test selector → answer exchanges, queued/pre-install aborts, failure, cancellation, reload/shutdown, independent waits and privacy. Keep passive UIs/overlays unmarked, FIFO/grant rechecks intact, and never report question/answer text. Retain the limitation instead if dashboard accuracy is unnecessary; no raw OSC workaround.

## Retained dialog guidance (D2)

**Maintenance-only; can wait.** **1.3 → 1.4 D1** remains pending: [shared guidance](../../agent/extensions/maintenance.md#shared-interactive-dialogs) and owning guides overstate inline-dialog replacement risk. Native stacking restores dialogs, also confirmed by current status probes. Narrow warnings to actual mode/focus/overlay limitations and add stack/cancellation controls when updating guidance. Keep the complete-exchange queue: stacking does not replace transaction serialization or scoped-grant rechecks.

## TDR dispositions

| Record | Disposition | Decisive evidence and remaining action |
| --- | --- | --- |
| [1200: transient trust](../../tdr/20261009-1200-propagate-transient-project-trust-to-subagents.md) | Still valid/open | Child arguments still omit explicit parent-only trust. Pi 1.5's saved-denial precedence fix is separate. Retain canonical/external/unresolved safeguards; trust matrix/local propagation acceptance remains. |
| [1204: physical request identity](../../tdr/blocked/20261009-1204-provider-request-physical-model-identity.md) | Still blocked | Target request hook/SDK forwarding remain payload-only. New assistant `responseModel` arrives after dispatch, not before mutation. Keep conservative Codex behavior; fake-adapter identity acceptance unmet. |
| [1205: Trash storage scope](../../tdr/20261009-1205-trash-history-all-projects-storage-policy.md) | Still open, policy pending | Conventional root only; readonly manager gives no configured-root provenance. Canonical-scratch scope tests pass. Choose support/refusal/conventional-only policy separately; preserve archive/Trash safeguards. |
| [1206: custom-dialog status](../../tdr/blocked/20261009-1206-custom-dialog-blocked-status.md) | **Host-unblocked; local acceptance pending** | D1 verifies the supported prerequisite. Recommend updating blocked status/version premise during authorized remediation, not closing the record. Actual local selector/answer/permission acceptance remains. |

No record status/content was changed. Only the index's two closure-evidence links were updated with explicit approval.

## Retained closure evidence

### TDR-1201: Clarify overlay remedy (resolved)

Closed on Pi 1.3 (`86c2c39`): supported callback-owned dialogs met the recorded input/layout/lifecycle acceptance. Current implementation is docked; **22 fullscreen + 6 regular** actual-host scenarios pass on 1.5. No live hardware, clipboard/link or provider-loop proof; focus/RPC limitations remain. [Coverage](../../agent/extensions/pi-compatibility/host-contract-coverage.md#clarify-inputtestts-and-clarify-hosttestts).

### TDR-1202: SDK/CLI resumed tools (resolved)

Closed on Pi 1.3 (`2767936`): restoration/restriction/lifecycle acceptance completed. Current SDK/actual-CLI resume/continue/fork and runtime switch/tree/reload controls pass apart from separate 1.4 expectation drift (C2). Picker/RPC protocol, default/cross-project storage and live provider/MCP acceptance remain unclaimed. [Coverage](../../agent/extensions/pi-compatibility/host-contract-coverage.md#sdk-resumetestts).

No complete shipped-and-enabled built-in replacement was found. Existing permissions/trust, RPC/editor, storage, footer, recovery and rendering limitations remain in the [owning guidance](../../agent/extensions/maintenance.md). Native stacking/status are partial overlap, not queue replacement or retirement authorization.
