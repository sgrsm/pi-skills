---
name: cross-review
description: Launches an automated cross-review in which Claude Code and Pi independently review the same target, cross-examine each other, and converge on one plan, then reports the result. Use only when the user explicitly asks for a cross-review, for both agents to review something, for a second opinion from the other agent, or for both agents to verify an applied cross-review plan. Not for an ordinary single-agent review.
---

# cross-review

`scripts/xreview.py` runs two fresh reviewer sessions, Claude Code and Pi. They review the target in parallel, cross-examine each other's reviews, and converge on one plan. The runner keeps `final.md` in an external run directory and saves a finished report copy in the reviewed project's root. A run makes up to about a dozen agent turns, each of which can take many minutes. You launch the run and report on it; you are not one of the reviewers.

## Write the brief

The reviewers see only the brief, not this conversation, so make it self-contained:

- **Target:** files, directories, or a diff, with paths relative to the working directory.
- **Criteria:** what to check, and any skill the user wants the reviewers to apply.
- **Constraints** the user stated, such as exclusions or a limit on findings.

Keep the brief neutral. Leave out your own findings and any earlier review from this conversation; otherwise the reviews are no longer independent. If the target or the criteria are unclear, ask the user before launching.

## Launch

Set `--cwd` to the repository that owns the target, so both reviewers cite the same paths. Resolve symlinks first: for a skill under `~/.claude/skills/` that links into `~/.pi/agent/skills/`, use `~/.pi`.

Run the script by its absolute path in this skill's directory, passing the brief on stdin:

```bash
python3 <skill-dir>/scripts/xreview.py review --cwd <repo> --name <short-name> --brief - <<'BRIEF'
<brief>
BRIEF
```

- If your shell tool can run a command in the background and notify you when it finishes, run it that way.
- Otherwise add `--detach`. The command returns at once and prints the run directory. When the user asks how the run is going, run `python3 <skill-dir>/scripts/xreview.py status <run-dir>`.

After the reviewers finish, the runner saves a copy of the finished report, for a review or a verification, in the reviewed project's root (the Git worktree root, or `--cwd` outside Git) under a unique `cross-review-*.md` name. Pass `--report-path <file>` only when the user names another location, or a path outside the project when the user forbids project writes. A relative path resolves from the project root; its parent directory must exist, and the file must not. Keep `--run-dir` outside the project; it holds transcripts and metadata, not the report copy.

Add `--drafter`, `--max-approval-turns`, `--claude-model`, `--claude-effort`, `--pi-model`, or `--pi-thinking` only when the user asks for them; `review --help` lists all options. After launching, show the user the brief you sent, the options you passed, and the run directory. If the user asks to stop the run, run `python3 <skill-dir>/scripts/xreview.py cancel <run-dir>`.

## Report the result

When the run has finished, read `<run-dir>/final.md` and give the user the saved report path printed by the command or `status`. If saving failed, relay the error and the external report location; do not claim the project-root save succeeded. Report the outcome briefly. When the brief names skills or has several criteria, add one sentence on which skills each reviewer loaded and which criteria led to no finding, from the report's "Skills loaded" line and "By criterion" sentence; say so if a reviewer did not load a skill the brief names. Then give the findings most severe first, with each problem's consequence and fix, without changing their meaning. Include remaining blocking disagreements, with both positions, and any warning that affects interpretation, such as omitted findings or plan items, added report items, or a report that could not be written. Remarks mark only decisions left to the user, not routine caveats or background.

Apply this reporting policy to your reply about a review or a verification:

- Summarize satisfied criteria or implemented items collectively in at most one sentence, identifying exceptions, for example: "All checked ACs are met except AC2 (unmet) and AC5 (partial); see below." Do not enumerate successful checks, fulfilled requirements, or met ACs, or add praise sections. Unchecked criteria are unverified, not met.
- Detail only problems and exceptions: defects, unmet or partially met criteria, test or verification gaps, regressions, material deviations, and unresolved disagreements. If there are no findings, say "No issues found within the reviewed scope" and mention only material verification limitations.
- Omit process narration, repeated conclusions, empty sections, and routine operational boilerplate. Preserve actionable warnings, limitations, and questions. Point to supporting details rather than reproducing transcripts, timing/cost tables, or session instructions; include resume commands only when needed for the user's next action.
- Cite repository-relative paths plus stable anchors: `Class.method`, `module.function`, or another named code symbol; document section or paragraph headings; configuration keys where applicable. Do not cite line numbers. If no named anchor exists, use the nearest heading and a short identifying excerpt.

`details.md` has the reviewers' exchange, notes, position changes, turns, and resume commands; read it only when `final.md` leaves a question open.

Present the reviewers' positions as theirs, and label any view of your own as yours. If a reviewer asked a question, relay it with the resume command shown under it: the user answers by resuming that reviewer's session. Don't act on the plan unless the user asks.

## Verify applied changes

When the user has applied a cross-review plan and asks both agents to check the changes, run `python3 <skill-dir>/scripts/xreview.py verify <run-dir>`, where `<run-dir>` is that review's run directory. By default it checks the uncommitted changes; pass `--diff <commit-or-range>` for committed ones, or `--patch <file>` for changes outside Git. Launch it the same way as a review, then use the `verify-N` directory it prints with `status` and `cancel`. When it finishes, read `verify.md`, give the saved report path or the save error as for a review, and apply the reporting policy above: summarize implemented items collectively and detail only exceptions, issues, material unplanned changes, disagreements, and warnings. `verify-details.md` retains all per-item verdicts, full reviewer responses, and resume commands; read it when the concise report leaves a question open.
