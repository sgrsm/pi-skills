# Pi 1.5.0: compatibility

## At a glance

**No immediate action found within the checked scope.** No rollback or extension disabling is indicated. The new break is in TypeScript validation, not a demonstrated runtime failure; repair the gate before the next extension change.

| Finding | Practical impact | What to do and when |
| --- | --- | --- |
| [Subagent enum typing](#subagent-enum-typing-c1) | Maintenance-only: typecheck stops verification | Fix before the next extension change. |
| [Retained resume expectations](#retained-resume-expectations-c2) | Maintenance-only: 18 known failures | Repair alongside typechecking, before relying on the gate. |
| [Retained MCP BOM mismatch](#retained-mcp-bom-mismatch-c3) | Low: missing/stale footer with BOM-prefixed config | Can wait; save without a BOM meanwhile. |
| [Custom-dialog status](02-simplification-and-debt.md#custom-dialog-status-d1) | Low: user waits still look like work externally | Host-unblocked; integrate before relying on dashboard status. |
| [Optional API adoption](03-api-opportunities.md) | Better cost provenance and shortcut hints | Routine maintenance; not an emergency. |

**Audit:** 20261105-014130 CET (UTC+01:00); requested **1.4.0 → 1.5.0**, baseline confirmed by user; installed CLI and validation runtime **1.5.0**.  
**State:** `494802383f23dc35a1b70a739cd9ecb6e47a720d`, initially clean; offline/source assessment complete, verification gate red; category complete.

[Simplification/debt](02-simplification-and-debt.md) · [API opportunities](03-api-opportunities.md)

C/D/A numbers identify findings in this assessment, not severity. Retained items identify their original interval below.

## Findings

### Subagent enum typing (C1)

- **Impact/timing:** Required maintenance-only repair **before the next extension change**. `npm run verify` stops at two TS2322 errors in [subagent execute/renderCall](../../agent/extensions/subagent/index.ts#L3125).
- **Evidence:** Pi 1.4 published `StringEnum` as TypeBox `TUnsafe<T>`; [1.5 publishes pi-schema `Schema<T>`](https://github.com/earendil-works/pi/blob/v1.5.0/packages/ai/src/utils/string-enum.ts). Mixed into `Type.Object`, `agentScope` loses its narrow type at lines 3125/3508. Pi's [extension loader view](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/src/core/extensions/pi-ai-extension-view.ts) retains TypeBox compatibility. Both isolated declaration controls pass; all extensions load. High confidence in development/runtime distinction.
- **Recommendation:** Define `AgentScopeSchema` through public `Type.Unsafe<AgentScope>({type:"string", enum:[…], …})`, preserving JSON shape/default and validation. Test valid/invalid scopes and inference, then typecheck/full verification. Avoid `any`, weakening trust checks, or a production import of the private loader view; a wholesale schema migration costs more.

### Retained resume expectations (C2)

From **1.3 → 1.4 C1**, still pending, not a new 1.5 regression. [sdk-resume.test.ts](../../agent/extensions/pi-compatibility/sdk-resume.test.ts#L143) still expects only recorded tools before startup, contrary to default-active extension restoration introduced in 1.4. Final target results reproduce the same **17 leaf failures plus parent**. Update phase-specific expectations and coverage guidance before trusting the gate; preserve off/depth/exclusion, relay, recorded-removal and default-inactive controls. Do not change production activation policy.

### Retained MCP BOM mismatch (C3)

From **1.3 → 1.4 C2**, still pending. Pi accepts a leading BOM; [parseMcpStatuses](../../agent/extensions/mcp-status/state.ts#L50) still uses raw `JSON.parse`. The earlier isolated lifecycle reproduction remains comparison evidence, not rerun here; current source confirms the mismatch. **Low impact; can wait** unless the footer misleads you. Strip one leading BOM and add BOM/trust/cache-transition regressions, retaining malformed-config caching and configuration-only status. Saving without a BOM avoids the trigger.

## Validation

Host: `<repo>/agent/install/releases/1.5.0/node_modules/@earendil-works/pi-coding-agent`; Node **22.19.0**. Managed selection, fresh CLI, package metadata and SDK diagnostics agree; the already-running TUI process's version was not independently introspected. Initially no tracked changes.

Commands run from `agent/extensions`, with `PI_HOST_PACKAGE_ROOT` selecting that host. Both `TMPDIR` and `PI_PERMISSIONS_TEST_SCRATCH_ROOT` selected the **canonical** session-supplied scratch root. Authorization came from the session; real-directory, current-owner, 0700, protected-path exclusion and marker checks passed. Tests used a readiness marker and private descendants; managed-root metadata was unchanged.

| Check | Result / what it establishes |
| --- | --- |
| `sync:pi-host-deps`, then `check:pi-host-deps` | Five stale 1.4 symlinks refreshed to verified 1.5-tree packages after canonical-parent containment and symlink-only-entry checks; check passed. No manifest/install changes. |
| `npm run verify` | Link check passes; typecheck fails with exactly the two C1 errors; combined command stops before tests. |
| Independent `npm test` | **906 total: 888 passed, 18 failed**, no cancelled/skipped/TODO. All final failures are C2. |
| Scratch TypeScript declaration isolation | Replacing only pi-ai resolution with its 1.4 declarations, or the target loader's TypeBox view, each exits 0. Diagnostic only, not an applied fix. |
| Public loader / positive acceptance | All 12 runtime extensions load without errors. Gate includes real CLI resume/continue/fork, restoration restrictions, and **22 fullscreen + 6 regular** actual-host Clarify scenarios. |
| Public host status probe | **19 checks per mode** pass in fullscreen/regular: opt-in visibility, independent waits, passive/overlay controls, failure, completion, cancellation and reload-shutdown clearing. Existing Clarify does not opt in; not local acceptance/closure. |

The [current validation owner](../../agent/extensions/maintenance.md#extension-verification) defines no separate diagnostic command; positive requirements are normal tests.

## Coverage and gaps

All **12** runtime entrypoints are auto-enabled; none disabled. Source/guides/limitations and target tests checked:

- **clarify, web-search, subagent:** availability, exposure, structured prompts, policy, lifecycle and restored tools; saved modes on/on/auto. C1/C2 and debt/API findings qualify results.
- **permissions, git-inspect, trash-history:** guards, fixed read-only operations, trust boundaries, archive/scope/confirmation controls.
- **mcp-status, response-timer, hide-tool-output, short-paths:** config/footer/timing and native-wrapper/render/image/reload controls; hiding and short paths saved on. C3 remains.
- **handoff, codex-verbosity:** summary/thinking omission, editor gating and conservative direct-legacy payload controls.
- **Infrastructure:** shared dialogs, footer/state/tool availability, compatibility harnesses, host dependency resolution and manifests assessed separately from runtime extensions.

[Official release](https://github.com/earendil-works/pi/releases/tag/v1.5.0) and release API show no intermediate release; fetched tagged changelog matches installed material. The prior 1.4 assessment was red, not a successful full baseline. Native trust-denial, process handling and rendering improvements need no local compatibility fix.

Live terminal/OSC dashboard, external editor, RPC dialog protocol, provider/router/MCP/OAuth and paid-child workflows remain unverified. Worker saturation/performance and full custom-run scheduling are unmeasured. TDR-1206 still needs actual local selection/answer/permission integration acceptance; fake-terminal host support is not that acceptance. See [coverage limits](../../agent/extensions/pi-compatibility/host-contract-coverage.md).
