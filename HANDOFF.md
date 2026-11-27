# Threat-modeler handoff

**Last updated:** 2026-11-27

## Project Manager return

### PMR-120

- **Result:** Complete.
- **Component/profile:** `threat-modeler` / hidden
  `threat-modeler-owner`.
- **Source Project Manager commit:**
  `8e6610fc18d03eb8d07e70cc57174edc3456e668`.
- **Source request blob:**
  `7508420cd5a91239eb77bdc2198d15c133dbf91f`.
- **Bound SOT SHA-256:**
  `5ccaf1d8a7f4a11a5169595a7744d36b99d6641c6d99cc24f1215aeefe4c1a68`.
- **Baseline HEAD:** `c4126b6d77f7cd14f7477795e3b8b971b6b58b37`.
- **Work commit:** `ca8fa3cf9a043cffbb083f5c0bc5f5eb8b61cba7`.
- **Return commit:** `SELF`, the immutable commit whose tree contains this
  return record. Its resolved full ID is provided in
  `OWNER_AGENT_RESPONSE_V1`.
- **Changed paths:** `.github/agents/threat-modeler-owner.agent.md`,
  `.github/copilot-instructions.md`, `AGENT-INTERFACE.md`, `README.md`,
  `tests/validate-agent.sh`, and `HANDOFF.md`.
- **Result detail:** Registered a model-invocable, non-user-invocable owner
  pinned to `gpt-5.6-sol` with `max` / `long_context` invocation defaults,
  exact single-PMR fail-closed checks, repository-only writes, one maintained
  executable, bounded local Git authority, durable return semantics, and
  static contract coverage. The existing `threat-modeler` and
  `threat-model-maintainer` profile files are unchanged.
- **Validation:** `bash ./tests/validate-agent.sh --agents-only` passed with
  140 tests and zero failures; `git diff --check` passed. Packet and generated
  tasking identities matched. In accordance with the launcher contract, no
  parent or sibling command was run to rehash or resolve tasking.
- **Known failures:** None.
- **Branch/upstream:** `main` / `origin/main`; at the return commit the branch
  is two commits ahead and zero behind.
- **Backup state:** Both PMR-120 commits are local only. No push was performed;
  `origin/main` remains
  `c4126b6d77f7cd14f7477795e3b8b971b6b58b37`.
- **Active-session state:** This human-started PMR-120 bootstrap was the sole
  observed component writer. It has no child or background process and is
  released when the verified `OWNER_AGENT_RESPONSE_V1` is emitted.
- **Reservation state:** Released/not held. The launcher-established
  sole-writer state used no durable component reservation, and no reservation
  remains.
- **Requested Project Manager action:** After the responsible human confirms
  this session release, verify the work and return commits and reconcile
  PMR-120. Any owner discovery/isolation handshake remains a distinct,
  separately allocated read-only request; this return does not authorize
  write-enabled dispatch.
- **Explicit exclusions preserved:** PMR-064 and PMR-117 remain separate and
  unselected. No threat package, paused model, target, sibling, queue, outbox,
  remote, branch, tag, risk disposition, acceptance, publication, release, or
  other human gate changed.

### PMR-120 correction

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-120` | `completed` | Work commit `71bca3fe100737ab60e367b22d997d874f938b3d`; return commit `SELF`; paths `.github/agents/threat-modeler-owner.agent.md`, `.github/copilot-instructions.md`, `AGENT-INTERFACE.md`, `README.md`, `tests/validate-agent.sh`, and `HANDOFF.md` | `bash ./tests/validate-agent.sh --agents-only`: 148 passed, 0 failed; `git diff --check`: passed; known failures: none | `main` / `origin/main`; at `SELF`, 4 ahead and 0 behind, clean; both correction commits local only, no push; active session is `self` until the live response releases it; reservation released/not held | Verify the work and return commits, then reconcile and close `PMR-120`; do not infer a push, adoption handshake, or any human gate |

- **Source Project Manager commit:**
  `8fb5d524e9217abb364cd627edcf6bfa72a36658`.
- **Source request blob:**
  `b6160d3130163ede106141c8cb9494222e16186d`.
- **Bound SOT SHA-256:**
  `5ccaf1d8a7f4a11a5169595a7744d36b99d6641c6d99cc24f1215aeefe4c1a68`.
- **Baseline HEAD:** `bbbc5349943c3a7d64ced24f19f90d6e0c50ea06`.
- **Result detail:** Replaced the legacy flat owner response with the exact
  structured `OWNER_AGENT_RESPONSE_V1` field set and all six live states;
  preserved the progress, needs-human, completed, and null-push invariants;
  aligned durable results to all six standard values; and added schema-level
  contract tests. The existing user-facing profiles remain unchanged.
- **Validation boundary:** The focused agent-profile suite and diff checks
  cover this correction. The package-reading full suite and generated-index
  check were not run because they are outside this maintenance-only owner's
  package-inspection boundary.
- **Backup state:** `origin/main` remains
  `c4126b6d77f7cd14f7477795e3b8b971b6b58b37`; no fetch, push, remote, branch,
  or tag change was performed.
- **Active-session state:** This session is the sole observed writer and is
  released when its verified live response is emitted. It has no child or
  background process.
- **Reservation state:** Released/not held; no durable component reservation
  was created.
- **Explicit exclusions preserved:** PMR-064 and PMR-117 remain separate and
  unselected. No model, package, target, sibling, queue, outbox, remote, risk
  disposition, acceptance, publication, release, or other human gate changed.

### PMR-121

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-121` | `completed` | Work commit `c156c0a0bf195f3179d8afb52ff0d1bb33d2fc88`; return commit `SELF`; work paths `.github/agents/threat-evidence.agent.md`, `.github/agents/threat-model-maintainer.agent.md`, `.github/agents/threat-model-review.agent.md`, `.github/agents/threat-modeler-owner.agent.md`, `.github/agents/threat-modeler.agent.md`, `.github/agents/threat-research.agent.md`, `.github/copilot-instructions.md`, `AGENT-INTERFACE.md`, `README.md`, and `tests/validate-agent.sh`; return path `HANDOFF.md` | `bash ./tests/validate-agent.sh --agents-only`: 148 passed, 0 failed; `git diff --check`: passed; known failures: none | `main` / `origin/main`; at `SELF`, 6 ahead and 0 behind, clean; both PMR-121 commits local only, no push; active session is `self` (this human-started direct session) until it ends; no writer lock, reservation, or preflight log was taken | Verify the work and return commits, then reconcile and close `PMR-121`; do not infer a push or any human gate |

- **Carry path:** Direct ordinary component session under the
  `PMD-20261006-001` recorded exception in
  `workspace://project-manager/outbox/OWNER-RUNBOOK.md` ("Direct carry for
  PMR-121 and PMR-122"). No hidden owner was dispatched. The session ran on
  `claude-opus-5.5` at reasoning effort `max` with a runtime-reported
  1,000,000-token context limit, consistent with `long_context`.
- **Source:** The `open` / `P3` `PMR-121` row in
  `workspace://project-manager/outbox/component-requests.md` was read on
  2026-10-13 (UTC) with read-only file tools. No dispatch packet, Project
  Manager commit, request blob, or tasking SOT SHA-256 was bound, and no
  parent or sibling command was run. Read-only file tools also consulted the
  runbook, `workspace://project-manager/templates/owner-return.md`, and the
  aligned `component://analysis-workbook/.github/agents/` pins as precedent.
- **Baseline HEAD:** `e6aed9fa9ec08ce2455c578b1dc219266ee44cb8` on clean
  `main`, 4 ahead and 0 behind `origin/main`, with no Git lock, stash, or
  additional worktree, matching the row's survey.
- **Return commit:** `SELF`, the commit that adds this record. Its resolved
  full ID is reported in the session's final response.
- **Result detail:** Line 5 of all six `.github/agents/*.agent.md` profiles,
  the complete set present, now reads `model: claude-opus-5.5`. The hidden
  owner's invocation defaults are `claude-opus-5.5` / `max` /
  `long_context`. The owner dispatch pin in `.github/copilot-instructions.md`,
  `AGENT-INTERFACE.md`, and `README.md`, and the owner model assertion in
  `tests/validate-agent.sh`, now match. As in the analysis-workbook
  precedent, only the owner profile states effort and context defaults; the
  other profiles carry the model pin.
- **Review requirements:** No standing different-model iterative evaluation,
  separate scope review, or deep security review requirement exists in this
  repository, so none was removed. The in-engagement `threat-model-review`
  step (skill Phase 8) is unchanged and now uses the same model.
- **Validation boundary:** `--agents-only` is the narrowest mode covering the
  changed profiles and owner contract. Documentation edits were checked by
  diff review; a repository search outside `models/` finds the superseded
  pin only in the preserved historical records named below. The
  package-reading full suite and generated-index check were not run because
  they read model packages, outside this owner maintenance boundary.
- **Backup state:** `origin/main` remains
  `c4126b6d77f7cd14f7477795e3b8b971b6b58b37`. The four PMR-120 commits and
  both PMR-121 commits are local only; no fetch, push, remote, branch, or tag
  change was performed.
- **Active-session state:** This human-started session is the sole observed
  component writer and has no child or background process; it is released
  when the session ends. Process-level absence of other sessions was not
  checked by command; the runbook assigns that pre-launch confirmation to the
  responsible human.
- **Explicit exclusions preserved:** No `models/TM-*` package (including
  paused `TM-20260911-001`), `THREAT-MODEL-RUN-COMPARISON-20260906.md`, skill,
  template, script, index, queue, outbox, target, sibling, or parent file
  changed. Historical model names in the `AGENT-INTERFACE.md` probe note and
  earlier returns are unchanged. Parked `PMR-064` and `PMR-117` are neither
  performed nor un-parked. No risk disposition, acceptance, publication,
  release, or other human gate changed.

### PMR-142

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-142` | `completed` | Work commit `e59051fe58895302b641dacd82817fa34f6d5a1b`; return commit `SELF`; work paths `.github/agents/threat-model-maintainer.agent.md`, `.github/agents/threat-modeler.agent.md`, `.github/copilot-instructions.md`, `AGENT-INTERFACE.md`, `HANDOFF.md`, `README.md`, and `tests/validate-agent.sh`; return path `HANDOFF.md` | `bash ./tests/validate-agent.sh --agents-only`: 207 passed, 0 failed; `bash ./tests/validate-agent.sh`: 293 passed, 0 failed; `bash ./scripts/update-index.sh --check`: exit 0; `git diff --check`: passed; the new checks fail against the unchanged `aba3350` tree (54 failed); known failures: none | `main` / `origin/main`; at `SELF`, 2 ahead and 0 behind last-fetched `origin/main` `aba3350`, clean; both PMR-142 commits local only, no fetch or push; active session is `self` (this human-started direct session) until it ends; no writer lock, reservation, or preflight log was taken | Verify the work and return commits, then reconcile and close `PMR-142`; decide whether the paused package's own private-`origin` records need a separate request; do not infer a push or any human gate |

- **Carry path:** Direct ordinary component session, as the row's note
  directs, started with the pinned `PMR-142` command in
  `workspace://project-manager/outbox/OWNER-RUNBOOK.md` ("P1-P4
  publication-gate adoption"). No hidden owner was dispatched. The session
  reports model `claude-opus-5.5`; the launch command's reasoning effort
  `max` and context `long_context` were not independently observed.
- **Source:** The `open` / `P1` `PMR-142` row in
  `workspace://project-manager/outbox/component-requests.md` was read on
  2026-11-16 (UTC) with read-only file tools. No dispatch packet, Project
  Manager commit, request blob, or tasking SOT SHA-256 was bound, and no
  parent or sibling command was run. Read-only file tools also consulted
  `PMD-20261108-001`, `PMD-20261012-002`, the vendored skill
  `workspace://project-manager/user-assets/skills/beryllium-publication-gate/SKILL.md`,
  the runbook, `workspace://project-manager/templates/owner-return.md`, and,
  as wording precedent, the closed `PMR-141` sections in
  `component://security-reviewer/`.
- **Baseline HEAD:** `aba335079e437a9a9b1643a0d9d5d8e20fce59f5` on clean
  `main`, 0 ahead and 0 behind last-fetched `origin/main`, with no Git lock,
  stash, or additional worktree, matching the row's 2026-11-15 note that the
  responsible human's 2026-11-10 backup run pushed the six PMR-120 and
  PMR-121 commits.
- **Return commit:** `SELF`, the commit that adds this record. Its resolved
  full ID is reported in the session's final response.
- **Result detail:** One `## Publication gate` section, identical in
  `.github/copilot-instructions.md`, `AGENT-INTERFACE.md`, and the
  maintainer profile, states that `origin` is public. Before any push to a
  public remote, public repository creation, visibility change, or public
  release, pull-request, issue, or wiki text, and on `check publication gate`
  or an obvious variant, the agent loads the user-level
  `beryllium-publication-gate` skill and applies the gate's
  `check --repo . --remote <remote>` command (and, after fetching every ref
  including tags, `audit --repo . --all-refs` before public repository
  creation or a visibility change), each in the exact `python3 -I -B` form
  the row gives.
  It continues only on exit 0, stops on exit 1 or 2, never bypasses hooks,
  and calls a non-public model `unlisted` with nothing else said about it.
- **Command admission:** The maintainer, the only profile with Git delivery
  authority, runs both commands; they are admitted in its execution rule and
  in the execution boundaries of the instructions and interface. Its push
  contract now runs `check` for the upstream remote before every push, and
  its former allowance to bypass hooks when explicitly named is removed. The
  orchestrator and hidden-owner execute allowlists are unchanged and exclude
  the commands. A short orchestrator section maps the trigger phrase to
  giving the human the exact command or directing the request to
  `/agent threat-model-maintainer`. `README.md` points to the sections.
- **Contract test:** `tests/validate-agent.sh` gains line-wrap-tolerant text
  helpers and 59 `--agents-only` checks covering the section, the admission,
  the maintainer's pre-push gate and hook rule, the orchestrator mapping, and
  the unchanged allowlists.
- **Handoff correction:** The "Current TM run: paused" delivery paragraph and
  the historical 2026-08-29 section no longer call `origin` private or a
  private backup. They state that `origin` is public (`PMD-20261012-002`),
  that its pushed history, including the paused package, is publicly
  readable, and that a push is not package promotion, publication approval,
  model approval, risk acceptance, or resumption. The historical section
  records the correction and drops its "Nothing has been published publicly"
  sentence.
- **Validation boundary:** The full suite and index check read only the
  synthetic fixtures and the generated index; no package changed. Outside the
  component suite, the installed gate's read-only
  `check --repo . --remote origin` over the work commit classified `origin`
  public and passed (13 items, exit 0). Passing the gate is not publication
  approval. Any re-check after this return commit is reported only in the
  session's final response.
- **Left unchanged for a decision:** The paused package's own records still
  describe a private `origin`: line 26 of
  `models/TM-20260911-001-helium-te-poc-astra/HANDOFF.md`, line 80 of its
  `RUN-MANIFEST.md`, and the append-only activity rows `ACTIVITY-018` and
  `ACTIVITY-028`. `PMR-142` names only the component handoff and excludes
  model work, so correcting them would need superseding records in that
  package under a separate request.
- **Backup state:** `origin/main` remains
  `aba335079e437a9a9b1643a0d9d5d8e20fce59f5` as last fetched. Both PMR-142
  commits are local only; no fetch, push, remote, branch, or tag change was
  performed. Pushing them publishes them and remains the responsible
  human's action through the gate.
- **Active-session state:** This human-started session is the sole observed
  component writer and has no child or background process; it is released
  when the session ends. Process-level absence of other sessions was not
  checked by command; the runbook assigns that pre-launch confirmation to the
  responsible human.
- **Explicit exclusions preserved:** No `models/TM-*` package (including
  paused `TM-20260911-001`), skill, template, script, index, queue, outbox,
  target, sibling, or parent file changed, and the specialist and hidden-owner
  profiles are unchanged. Parked `PMR-064` and `PMR-117` are neither
  performed nor un-parked. No push, visibility change, risk disposition,
  acceptance, publication, release, or other human gate changed.

### PMR-142 addendum: remaining decisions

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-142`; proposed requests A, B, and C below | `information` | Pushed `PMR-142` work `e59051fe58895302b641dacd82817fa34f6d5a1b` and return `d51833db0acf010e3400d3d3883fbe810a5f1a13`; this addendum commit `SELF`, path `HANDOFF.md` | `bash ./tests/validate-agent.sh`: 293 passed, 0 failed; `bash ./tests/validate-agent.sh --agents-only`: 207 passed, 0 failed; `bash ./scripts/update-index.sh --check`: exit 0; `git diff --check`: passed; known failures: none | `main` / `origin/main`; the responsible human pushed both `PMR-142` commits, which published them, and the local remote-tracking reflog records `update by push` to `d51833d` at 2026-11-16T20:13:42Z; at `SELF`, 1 ahead and 0 behind, clean, not pushed; active session is `self` until it ends | Close `PMR-142` against the pushed commits; allocate requests for A, B, and C as written or amended, and put A to the responsible human as a decision; do not infer any decision, push, or gate |

The Project Manager allocates request numbers; this component does not.
Proposed priorities are suggestions that the responsible human may change.

#### Proposed request A: private content in the public repository

- **Component:** `threat-modeler`; the decision is the responsible human's.
- **Request:** Decide how this component's `private` content relates to its
  public `origin`. For content already published, namely
  `models/TM-20260901-001-helium-te-poc/`,
  `models/TM-20260904-001-helium-te-poc-fable51/`,
  `models/TM-20260911-001-helium-te-poc-astra/`, and
  `THREAT-MODEL-RUN-COMPARISON-20260906.md`: keep it public as it is, remove
  it from the public tree from now on (history still serves it), or contain
  it (private visibility, history rewrite, or cache purge, each a
  responsible-human action). For future engagements: keep pushing packages
  to the public `origin`, so that `private` records approval state rather
  than confidentiality and the owner rewords its rules and intake; keep
  packages off the public remote, for example in a separate private
  repository; or return this repository to private. The owner then aligns
  its instructions, profiles, skill, tests, and README with the decision.
- **Basis:** `PMD-20261012-002` keeps the repository public and leaves
  undecided whether private-intended content already there should stay.
  All three packages record `Distribution: private`, and the comparison
  records `Handling: private`; all four are in the public `origin/main`
  history (added at `026e6c9`, `0d5bed3`, `dae994b`, and `5bf6a4b`). Their
  evidence ledgers label 145 of 159 entries `internal` or `private` and 66
  `not-approved` for redistribution (`TM-20260901-001`: 46 of 46 and 29;
  `TM-20260904-001`: 65 of 67 and 3; `TM-20260911-001`: 34 of 46 and 34).
  The skill blocks `public-candidate` promotion for such evidence, yet the
  packages are publicly readable. The publication gate scans for
  denylisted terms, not package distribution.
- **Proposed priority:** `P1`. The exposure is ongoing, and the next
  engagement's `private` package would be published by its first push. The
  responsible human may set `P0` if any labelled item is a real disclosure.
- **Note:** The labels are the component's own conservative classification;
  whether the content is actually sensitive is not established here. Until
  the decision, the responsible human may hold new engagements or package
  pushes. No history rewrite, visibility change, or risk acceptance is
  implied.

#### Proposed request B: the paused package's delivery records

- **Component:** `threat-modeler`.
- **Request:** After A is decided, append superseding records to paused
  `TM-20260911-001-helium-te-poc-astra` that correct its private-`origin`
  delivery wording, without resuming the run or changing its analytical
  baseline.
- **Basis:** Line 26 of the package `HANDOFF.md`, line 80 of its
  `RUN-MANIFEST.md`, and activity rows `ACTIVITY-018` and `ACTIVITY-028`
  still describe a private backup. `PMR-142` excluded model work, and the
  package's activity history is append-only.
- **Proposed priority:** `P3`, after A, whose outcome may change the
  correction's wording.

#### Proposed request C: runtime check of skill loading

- **Component:** `threat-modeler`; the responsible human runs the probe.
- **Request:** In fresh `/agent threat-model-maintainer` and
  `/agent threat-modeler` sessions, say `check publication gate` and confirm
  that each profile, with its declared tools, actually loads the user-level
  `beryllium-publication-gate` skill; the maintainer then runs `check`, and
  the orchestrator only gives the command. If loading fails, the owner
  decides between declaring the needed tool and reading the installed
  skill file directly.
- **Basis:** The `## Publication gate` sections assume both profiles can load
  the skill, but neither declares a skill tool, and the Copilot CLI
  1.0.112-0 documentation does not say whether a restricted tool list
  allows skill loading. `AGENT-INTERFACE.md` holds that a declaration is not
  proof of effective tool access.
- **Proposed priority:** `P3`. Static contract tests cannot establish
  runtime tool exposure.

### PMR-159

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-159` | `completed` | Work commit `c9c5761594f9d63613b8babe72620335ae587b5c`; return commit `SELF`; work paths `.github/agents/threat-model-maintainer.agent.md`, `.github/agents/threat-modeler.agent.md`, `.github/copilot-instructions.md`, `.github/skills/beryllium-threat-modeling/SKILL.md`, `AGENT-INTERFACE.md`, `README.md`, `templates/publication-checklist.md`, `templates/scope.md`, and `tests/validate-agent.sh`; return path `HANDOFF.md` | `bash ./tests/validate-agent.sh --agents-only`: 266 passed, 0 failed; `bash ./tests/validate-agent.sh`: 352 passed, 0 failed; `bash ./scripts/update-index.sh --check`: exit 0; `bash ./scripts/validate-threat-model.sh` on each of the three packages: OK (complete); `git diff --check`: passed; the 59 new checks all fail against the unchanged `819f351` tree (207 passed, 59 failed); known failures: none | `main` / `origin/main`; at `SELF`, 3 ahead and 0 behind last-fetched `origin/main` `d51833d`, clean; `819f351` and both PMR-159 commits local only, no fetch or push; active session is `self` (this human-started direct session) until it ends; no writer lock, reservation, or preflight log was taken | Verify the work and return commits, then reconcile and close `PMR-159`; do not infer a push, promotion, or any human gate |

- **Carry path:** Direct ordinary component session, started by the
  responsible human with a prompt to carry `PMR-159` then `PMR-160` per
  `workspace://project-manager/outbox/OWNER-RUNBOOK.md` ("P2 PMR-159 and
  P3 PMR-160: threat-modeler public-content alignment"), validate locally,
  record the return here, run no sibling command, and not push. No hidden
  owner was dispatched. The session reports model `claude-opus-5.5`, and its
  own process command line pins `--reasoning-effort max` and
  `--context long_context`.
- **Source:** The `open` / `P2` `PMR-159` row and the `open` / `P3`
  `PMR-160` row in `workspace://project-manager/outbox/component-requests.md`
  and the decision
  `workspace://project-manager/records/decisions/PMD-20261116-002-threat-model-content-public.md`
  were read on 2026-11-24 (UTC), with the runbook,
  `workspace://project-manager/templates/owner-return.md`, and
  `PMD-20261012-002`. Reads used file viewers and read-only `ls`, `grep`,
  and `wc`; no parent or sibling script, Git command, or other executable
  was run. No dispatch packet, Project Manager commit, request blob, or
  tasking SOT SHA-256 was bound.
- **Baseline HEAD:** `819f3515e705a09877bff4f994980379f5eea481` on clean
  `main`, 1 ahead and 0 behind last-fetched `origin/main`
  `d51833db0acf010e3400d3d3883fbe810a5f1a13`, with no Git lock, stash, or
  additional worktree, matching the state `PMD-20261116-002` records.
- **Return commit:** `SELF`, the commit that adds this record. Its resolved
  full ID is reported in the session's final response.
- **Result detail:** The instructions, `AGENT-INTERFACE.md`, `README.md`,
  the skill, and the orchestrator and maintainer profiles now state that
  package distribution records responsible-human approval state, not
  confidentiality or repository visibility (`PMD-20261116-002`), and that
  every package starts `private`, meaning that no responsible human has
  promoted it. Promotion to `internal` or `public-candidate` still requires
  a complete `HUMAN-PROMOTION-NNN` record and maintained validation. Because
  `origin` is public, packages of any distribution may be pushed to it, and
  the push publishes them; each push passes the publication gate and needs
  the responsible human's explicit same-turn confirmation. A push neither
  requires nor implies promotion and changes no distribution field. Evidence
  `Sensitivity` and `Redistribution` labels keep their meaning, and
  publishing a package does not approve redistributing the evidence it
  cites. The comparison's `Handling: private` label likewise records
  approval state, and content already in `origin` stays public as it is.
  `README.md` no longer says that broader distribution requires a promotion
  record, and "private package" wording now names the initial distribution
  `private`.
- **Intake:** Skill intake item 9 and orchestrator intake item 8 now tell
  the user that distribution records approval state, not confidentiality,
  because a gated, human-confirmed push to the public `origin` publishes a
  package whatever its distribution. The `EFFECTIVE THREAT-MODEL SCOPE`
  block gains a `Publication:` line saying the same.
- **Promotion records:** Under this component's promotion rules,
  `PMD-20261116-002` is the basis for publishing packages, not a promotion:
  it is not a `HUMAN-PROMOTION-NNN` record, is never transcribed into one,
  and changes no distribution field. The three published packages keep
  `Distribution: private` and their empty promotion records, and the
  comparison keeps `Handling: private`. The validator's promotion checks are
  unchanged. For future packages only, the checklist template says that
  distribution records approval state and that a push publishes without
  promoting, and the scope template's first activity row says the draft is
  allocated with initial distribution `private`.
- **Contract test:** `tests/validate-agent.sh` gains 59 `--agents-only`
  checks for the statements above, the intake wording, the maintainer's new
  `## Package distribution` section, the two templates, and the removal of
  the superseded wording. All 59 fail against the unchanged tree.
- **Unchanged:** The shared `## Publication gate` sections are unchanged.
  The hidden-owner and specialist profiles, scripts, validator, generated
  index, and every `models/` file are unchanged.
- **Validation boundary:** The suites read synthetic fixtures; the three
  package validations read the real packages read-only. The publication
  gate was not run, because nothing was pushed.
- **Backup state:** `origin/main` remains
  `d51833db0acf010e3400d3d3883fbe810a5f1a13` as last fetched. `819f351` and
  both PMR-159 commits are local only; no fetch, push, remote, branch, or
  tag change was performed. Pushing them publishes them, which
  `PMD-20261116-002` allows, and remains the responsible human's action
  through the gate.
- **Active-session state:** This human-started session is the sole
  component writer. A local process check at its start found no other
  Copilot process working in this repository and no Git lock. It has no
  child or background process, continues with `PMR-160`, and is released
  when it ends.
- **Explicit exclusions preserved:** No `models/TM-*` package,
  `THREAT-MODEL-RUN-COMPARISON-20260906.md`, `THREAT-MODELS.md`, script,
  queue, outbox, target, sibling, or parent file changed. `PMR-160` is
  carried in its own commits; `PMR-161` is not performed. Parked `PMR-064`
  and `PMR-117` are neither performed nor un-parked. No promotion,
  distribution change, push, visibility change, risk disposition,
  acceptance, publication, release, or other human gate changed.

### PMR-160

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-160` | `completed` | Work commit `d33d5d1d4306f33922fee5d6c46a7ae62215eaf1`; return commit `SELF`; work paths `models/TM-20260911-001-helium-te-poc-astra/HANDOFF.md`, `models/TM-20260911-001-helium-te-poc-astra/RUN-MANIFEST.md`, and `HANDOFF.md` (section "Current TM run: paused"); return path `HANDOFF.md` | `bash ./scripts/validate-threat-model.sh models/TM-20260911-001-helium-te-poc-astra`: OK (complete); the same with `--baseline` against an exported copy of the package at `51764ef`: OK; all 14 `BLIND-FREEZE.md` hashes match; `bash ./tests/validate-agent.sh`: 352 passed, 0 failed; `bash ./tests/validate-agent.sh --agents-only`: 266 passed, 0 failed; `bash ./scripts/update-index.sh --check`: exit 0; the other two packages: OK (complete); `git diff --check`: passed; known failures: none | `main` / `origin/main`; at `SELF`, 5 ahead and 0 behind last-fetched `origin/main` `d51833d`, clean; `819f351`, both PMR-159 commits, and both PMR-160 commits local only, no fetch or push; active session is `self` (this human-started direct session) until it ends; no writer lock, reservation, or preflight log was taken | Verify the work and return commits, then reconcile and close `PMR-160`; do not infer resumption of the run, a push, promotion, or any human gate |

- **Carry path:** The same direct session as `PMR-159`, after that
  request's return commit `51764ef77ef9b4fb4abfb30dae0e85d8fc5e7eec`, which
  is this request's baseline HEAD. The source reads are those recorded
  under `PMR-159`, including the row's note that the superseding records
  should state that `origin` is public and that the package's content is
  public by `PMD-20261116-002`.
- **Return commit:** `SELF`, the commit that adds this record. Its resolved
  full ID is reported in the session's final response.
- **Method:** The package's own precedent for its `PMR-028` delivery
  records (`c4126b6`) replaced current-state delivery text in place and
  appended superseding activity rows. This correction follows it: current
  text is corrected, and the append-only activity history gains rows that
  name what they supersede.
- **Result detail:** In the package `HANDOFF.md`, the delivery paragraph
  under "Overall position" (formerly line 26, "backed up to private
  `origin/main`") now says that current `main` was pushed to `origin/main`;
  that `origin` is the public `beryllium-project/threat-modeler`, kept
  public on 2026-10-12 (`PMD-20261012-002`), so the package is publicly
  readable; and that by `PMD-20261116-002` its content is public and stays
  public as it is, with its `private` distribution recording approval
  state, not confidentiality. The "Distribution and validation" sentence
  that called the same maintenance "private-backup maintenance" (line 115,
  not named in the row but the same delivery wording) now names commit and
  push maintenance and the later correction. New `ACTIVITY-019` supersedes
  the private-backup wording of `ACTIVITY-018` and of those two passages.
  In `RUN-MANIFEST.md`, the "Git delivery" phase row (line 80) now says the
  same, and new `ACTIVITY-029` supersedes the private-backup wording of
  `ACTIVITY-028` and of that row. The component handoff's "Current TM run:
  paused" section gains a paragraph pointing to both records.
- **Preserved records:** Activity IDs are artifact-scoped. The row's
  `ACTIVITY-018` is the package `HANDOFF.md` row, and its `ACTIVITY-028` is
  the `RUN-MANIFEST.md` row; `RUN-MANIFEST.md`'s own `ACTIVITY-018` is an
  unrelated review record. `ACTIVITY-018`, `ACTIVITY-028`, and every
  earlier activity row in both files are byte-identical.
- **Not resumed; baseline unchanged:** `Run state: Paused`, the next action
  (await explicit resumption), and `Distribution: private` are unchanged.
  No evidence, search, model, review, iteration, diagram, scope, checklist,
  or `BLIND-FREEZE.md` file changed. No identifier other than the two
  activity rows was allocated, and the two decisions are cited in activity
  text, not admitted as evidence. All 14 `BLIND-FREEZE.md` hashes match
  after the change.
- **Validation boundary:** Baseline mode checks append-only records in the
  package `HANDOFF.md` and `scope.md`, not `RUN-MANIFEST.md`, whose
  unchanged rows `ACTIVITY-001` to `ACTIVITY-028` were compared separately.
  No repository test was added: the maintained validator and the hash
  comparison cover this records-only change. The publication gate was not
  run, because nothing was pushed.
- **Backup state:** `origin/main` remains
  `d51833db0acf010e3400d3d3883fbe810a5f1a13` as last fetched. `819f351`,
  `c9c5761`, `51764ef`, `d33d5d1`, and this return commit are local only;
  no fetch, push, remote, branch, or tag change was performed. Pushing them
  publishes them, which `PMD-20261116-002` allows, and remains the
  responsible human's action through the gate.
- **Active-session state:** This human-started session is the sole
  component writer. It has no child or background process and is released
  when it ends.
- **Explicit exclusions preserved:** No other package (neither
  `TM-20260901-001` nor `TM-20260904-001` holds delivery wording),
  `THREAT-MODEL-RUN-COMPARISON-20260906.md`, `THREAT-MODELS.md`, rule,
  profile, skill, template, test, script, queue, outbox, target, sibling,
  or parent file changed. `PMR-161` is not performed. Parked `PMR-064` and
  `PMR-117` are neither performed nor un-parked. No resumption, promotion,
  distribution change, push, visibility change, risk disposition,
  acceptance, publication, release, or other human gate changed.

### PMR-064

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-064` | `completed` | Work commit `a68bfe29761f8ed16b491fe8b4b987b4f503d8c8`; return commit `SELF`; work paths `.github/agents/threat-model-maintainer.agent.md`, `.github/agents/threat-modeler.agent.md`, `.github/copilot-instructions.md`, `.github/skills/beryllium-threat-modeling/SKILL.md`, `AGENT-INTERFACE.md`, `README.md`, and `tests/validate-agent.sh`; return path `HANDOFF.md` | At the work commit: `bash ./tests/validate-agent.sh --agents-only`: 337 passed, 0 failed; `git diff --check`: passed; the same suite over an export of the unchanged `21d8cc2` tree: 278 passed, 59 failed (every positive new check fails; the 12 that pass are guard refutations); known failures: none | `main` / `origin/main`; at `SELF`, 3 ahead and 0 behind last-fetched `origin/main` `21d8cc2`, clean; all three session commits local only, no fetch or push; active session is `self` (this Project Manager-started unattended session) until it ends; reservation held by the launcher and released when it exits | Verify the work and return commits, then reconcile and close `PMR-064`; do not infer a push or any human gate |

- **Result detail:** A new `## Project Manager startup discovery` section in
  `.github/copilot-instructions.md`, `AGENT-INTERFACE.md`, and both
  user-facing profiles maps `check Project Manager tasking` and its obvious
  case, singular, and plural variants to exactly
  `bash "${PWD%/*}/project-manager/scripts/project-tasking.sh" resolve .`,
  run from the registered logical workspace entry (`PMD-20260915-008`). It
  is the sole permitted sibling command: read-only startup discovery outside
  any threat-model package, not target execution, needing no scope
  confirmation, and starting no engagement. No other form, mode, or argument
  of the resolver, and no other Project Manager or sibling script, is
  admitted. Its validated output is discovery, not authorization: every row
  is presented with its `Assigned to` value, the human chooses among several
  open rows, maintenance goes to the maintainer and engagements to the
  orchestrator under their own gates, a request alone never resumes a paused
  run, and the maintainer's Git writes still need explicit authorization. An
  absent resolver or failed validation stops with a relaunch-or-repair
  instruction, and session-history, task/todo-database, background-agent,
  prior-chat, and memory fallbacks are forbidden.
- **Execution boundaries:** The instructions, interface, both profiles, the
  skill's non-negotiable boundaries, and `README.md` admit the resolver as
  the single sibling-command exception. It is not added to the orchestrator's
  maintained-helper allowlist, which is unchanged.
- **Scope choice:** The repository instructions also govern ordinary
  sessions, so the mapping names an ordinary session in this repository
  beside both profiles, as `PMD-20260915-008` requires for every owner
  context and as `PMR-117`'s basis expects of
  `.github/copilot-instructions.md`. The hidden owner and the write-disabled
  specialists never run the resolver; their profiles are unchanged.
- **Contract test:** `tests/validate-agent.sh` gains 71 `--agents-only`
  checks: the section and exact command in four documents; the
  no-other-form, discovery-not-authorization, stop-and-relaunch, and
  no-fallback wording; the boundary exceptions in each document; and
  refutations of any `PM_TASKING_*` form, of an allowlist bullet for the
  resolver, and of any resolver mention in the hidden-owner and specialist
  profiles.

### PMR-117

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-117` | `completed` | Work commit `aa173c72a3f700c5e04e92f4abc38fc8e71b98ba`; return commit `SELF`; work paths `.github/agents/threat-model-maintainer.agent.md`, `.github/agents/threat-modeler.agent.md`, `.github/copilot-instructions.md`, `.github/skills/beryllium-threat-modeling/SKILL.md`, `AGENT-INTERFACE.md`, `README.md`, and `tests/validate-agent.sh`; return path `HANDOFF.md` | At the work commit: `bash ./tests/validate-agent.sh --agents-only`: 406 passed, 0 failed; `git diff --check`: passed; the same suite over an export of the `PMR-064` tree `a68bfe2`: 340 passed, 66 failed (every tree-dependent new check fails; the 3 that pass are the unchanged-owner guard and two helper fixtures); known failures: none | `main` / `origin/main`; at `SELF`, 3 ahead and 0 behind last-fetched `origin/main` `21d8cc2`, clean; all three session commits local only, no fetch or push; active session is `self` (this Project Manager-started unattended session) until it ends; reservation held by the launcher and released when it exits | Verify the work and return commits, then reconcile and close `PMR-117`; do not infer a push or any human gate |

- **Result detail:** A new `## Workspace startup anchor` section, placed
  before `## Project Manager startup discovery` in
  `.github/copilot-instructions.md`, `AGENT-INTERFACE.md`, and both
  user-facing profiles, makes an ordinary session, the orchestrator, and the
  maintainer read the current `workspace://SOT.md` at session start, before
  resolving any target, sibling, workspace, or component path or running
  Project Manager tasking discovery (`PMD-20260929-003`). They hash it with
  the existing maintained
  `bash ./scripts/readonly-inspect.sh hash-file workspace SOT.md`, which
  rejects a non-regular or symlinked anchor, and compare the digest with the
  `Global startup/status SHA-256` pinned in
  `workspace://project-manager/outbox/tasking/threat-modeler.md`. An absent
  or unreadable anchor, a failed helper, an unavailable view or digest, or a
  mismatch stops startup until the Project Manager regenerates its views,
  and no remembered, cached, or inferred root, path, or status may
  substitute. The check is not tasking discovery and never presents or acts
  on the view's rows.
- **Preserved resolver contract:** Every `## Project Manager startup
  discovery` section now begins "Complete `## Workspace startup anchor`
  first." The exact resolver, its sole-sibling-command admission, and its
  no-fallback rule are otherwise unchanged, and the resolver independently
  fails closed on the same anchor. No executable was newly admitted: the
  hash helper is already on the orchestrator's allowlist and is a
  repository-local maintained script for the maintainer.
- **Other surfaces:** The orchestrator's guided intake resolves targets only
  after the check passes, the skill's Phase 1 carries the same precondition,
  the interface's Inputs table gains a `Global startup anchor` row, and
  `README.md` summarizes the procedure. The hidden owner already reads the
  current anchor and compares its packet's SOT SHA-256 with the generated
  view, so its profile is unchanged. `PMR-117` names only the two user-facing
  profiles, so the specialist profiles are unchanged; specialists work only
  inside a scope that the orchestrator freezes after the check.
- **Contract test:** 69 `--agents-only` checks: the section, helper command,
  procedure, and stop wording in four documents; heading order (the anchor
  before tasking in all four, and before guided intake in the orchestrator);
  the intake, skill, interface-row, and README statements; the unchanged
  owner SOT binding; and two fixtures proving that the order helper rejects
  reversed and missing headings.

### PMR-064 and PMR-117 session

- **Carry path:** The Project Manager started this ordinary session
  unattended under its standing automation `PMD-20261127-001`, with
  `owner-auto.sh run threat-modeler PMR-064 PMR-117`, push-blocked by deny
  rules and at the Git level. Its process command line pins model
  `claude-opus-5.5`, reasoning effort `max`, and context `long_context`. No
  human was present or asked anything, no hidden owner was dispatched, and
  no sub-agent was used.
- **Source:** Packet
  `workspace://project-manager/scratch/owner-auto/20261127T013530Z-threat-modeler-PMR-064-PMR-117.ZhHsfK/packet.md`,
  SHA-256
  `c0bf4ce3f83e1033f2d595de4570cdfb990f16c16624bd5636641454e7fdd20e`;
  Project Manager commit `6799a68611b7843acf463a49d495be923d8466c6`; request
  blob `0b48ebd7bf55d7576acffe911f0d3904c322bbb6`; bound SOT SHA-256
  `2230cb0758e09deb20a104d8091555cce9cf2267f31de84f4ff105bbb3dd070a`.
- **Baseline HEAD:** `21d8cc2eb265ea2a7194d2ba48dbe5f46fe91b49` on clean
  `main`, 0 ahead and 0 behind `origin/main`, with no Git lock, stash, or
  additional worktree. `pwd` and `pwd -P` both gave the repository root, a
  direct checkout. The only processes working in this repository were this
  session's own launcher-started Copilot process tree.
- **Tasking check:** The instructions in force at the start admitted no
  sibling script, so, as the packet directs, read-only file tools compared
  `workspace://project-manager/outbox/tasking/threat-modeler.md` with the
  packet. Commit, blob, SOT digest, and every field of both rows matched
  exactly; both rows are `open` / `P4` / `threat-modeler` in
  `workspace://project-manager/outbox/component-requests.md`, whose
  working-tree Git blob hash equals the bound blob; and the current
  anchor's SHA-256, from `sha256sum` and from
  `bash ./scripts/readonly-inspect.sh hash-file workspace SOT.md`, equals
  the bound digest.
- **Resolver use:** The resolver was not run in this session, before or
  after the work commits. A later packet for this component can name the
  admitted logical-entry form; the absolute form with `PM_TASKING_ROOT` and
  `PM_TASKING_WORKSPACE` stays unadmitted, so a packet that gives only that
  form leaves its session with the read-only comparison.
- **Inputs read:** `PMD-20260915-008`, `PMD-20260929-003`,
  `PMD-20261003-003`, `PMD-20261127-001`, `workspace://SOT.md`, the
  resolver `workspace://project-manager/scripts/project-tasking.sh` and
  `workspace://project-manager/outbox/tasking/README.md`, the launcher
  `workspace://project-manager/scripts/owner-auto.sh`,
  `workspace://project-manager/templates/owner-return.md`, the component
  card, and, as wording precedent, the closed `PMR-065` and `PMR-118`
  sections of `component://security-reviewer/` and the `PMR-066` section of
  `component://provenance-review/`. All reads were read-only, and no parent
  or sibling script or Git command was run. No sibling research or analysis
  was consumed, so `cross-repo-collaboration` did not apply.
- **Validation boundary:** Beyond the per-request results above, the full
  suite over a package-free export of `aa173c7` passed 491 and failed 1, the
  generated-index check, as expected because the export omits `models/` and
  the real `THREAT-MODELS.md`. The real-repository full suite and
  `bash ./scripts/update-index.sh --check` were not run, because they read
  model packages, which this maintenance-only session must not inspect. The
  publication gate was not run, because nothing was pushed. The content of
  `SELF`, validated before it was committed, gives
  `bash ./tests/validate-agent.sh --agents-only`: 406 passed, 0 failed;
  `git diff --check`: passed; and the package-free full suite: 491 passed,
  1 failed (the same expected index check).
- **Backup state:** `origin/main` remains
  `21d8cc2eb265ea2a7194d2ba48dbe5f46fe91b49` as last fetched. `a68bfe2`,
  `aa173c7`, and this return commit are local only; no fetch, push, remote,
  branch, or tag change was performed. `origin` is public, so pushing them
  publishes them, which remains the responsible human's decision through
  the gate (`PMD-20261127-001` item 5).
- **Active-session state:** This session is the sole component writer and
  has no child or background process. It ends when its Copilot process
  exits.
- **Reservation:** The session took no lock of its own. The launcher holds
  the component writer reservation and a shared global maintenance
  reservation while this session runs, and releases both when it exits; no
  reservation remains after that.
- **Explicit exclusions preserved:** No `models/TM-*` package was
  inspected, resumed, or modified, including paused `TM-20260911-001`. No
  `THREAT-MODELS.md`, `THREAT-MODEL-RUN-COMPARISON-20260906.md`,
  `RESEARCH-SOURCES.md`, script, template, queue, outbox, hidden-owner or
  specialist profile, target, sibling, or parent file changed. No engagement
  started and no other request was performed. No push, visibility change,
  risk disposition, acceptance, publication, release, or other human gate
  changed.

## Current TM run: paused

Established: the user requested an operational pause of `TM-20260911-001`
at 2026-09-11T23:52:08.181Z (16:52:08.181-07:00).
The package is `models/TM-20260911-001-helium-te-poc-astra/`.
Its completed private `MODEL-ITERATION-002`, `REVIEW-ITERATION-002`,
post-freeze comparison and hash-bound blind baseline are preserved.

Next action: await explicit user direction to resume. Do not automatically
start research, verification planning, an owner handoff, target-side work or
publication for this run. Its package `HANDOFF.md`, `scope.md` and
`RUN-MANIFEST.md` record the pause separately from analytical completion.

An explicitly requested format-only follow-up added seven PNG derivatives
alongside unchanged SVGs in that package. The TM run remains paused.

Repository delivery is complete under `PMR-028`. The owner package commit
`5bf6a4b` and Project Manager coordination carry `f4eb272` were reviewed,
maintained validation passed, and `main` was then pushed to `origin/main`.
`origin` is the public repository `beryllium-project/threat-modeler`, which
the responsible human chose to keep public on 2026-10-12
(`PMD-20261012-002`), so its pushed history, including this package, is
publicly readable, and every later push publishes. A push is not package
promotion, publication approval, model approval, risk acceptance or
resumption of the paused run; the package's `private` distribution field is
unchanged.

By the responsible human's decision `PMD-20261116-002`, the package's content
stays public as it is, and its `private` distribution records approval state
rather than confidentiality. Under `PMR-160`, the package's own delivery
records now say so: `ACTIVITY-019` in its `HANDOFF.md` and `ACTIVITY-029` in
its `RUN-MANIFEST.md` supersede their earlier private-backup wording, without
resuming the run or changing its analytical baseline.

## Project Manager tasking return

- `PMR-028`: complete as described above.
- `PMR-004`: adopted. `project-manager` is a registered exact-snapshot target
  while retaining its separate Tier 1 coordination role.
- `PMR-022`: adopted. `security-reviewer` is a registered exact-snapshot
  target.

Both registrations are enforced by `scripts/readonly-inspect.sh` and its
maintained contract tests. This owner maintenance changes no target or sibling
repository and grants no approval, acceptance, publication or release gate.

## Historical implementation handoff (2026-08-29)

The remaining sections preserve the earlier implementation handoff, including
its then-current empty-package and validation statements. They are historical,
not the current TM run state or permission to resume the paused run. Their
description of `origin` as a private remote was corrected on 2026-11-16 under
`PMR-142`: `origin` is public (`PMD-20261012-002`), and pushes to it publish.

### Overall position

The first complete component implementation is committed and backed up to
`origin`. The repository is an independent Git worktree. `origin` is
`https://github.com/beryllium-project/threat-modeler.git`, and `main` has been
pushed through the authenticated `xjamesmorris` account. Target and sibling
components were inspected read-only and were not modified.

The implementation includes:

- one user-facing `threat-modeler` orchestrator and three write-disabled
  specialists;
- registered-target and exact-snapshot rules;
- deterministic discovery and explicit mode confirmation;
- a private-first `TM-YYYYMMDD-NNN` package workflow;
- the hybrid STRIDE, attack-tree, risk, evidence, and coverage method;
- append-only model/review iterations and superseding evidence history;
- strict execution, public-query, assurance, and human-decision boundaries;
- collision-safe scaffolding, sanitized Git inspection, threat-material
  discovery, Graphviz rendering, generated indexing, semantic validation, and
  synthetic fixtures.

No real threat-model package has been created. `THREAT-MODELS.md` correctly
records an empty package set.

## Validation status

The complete maintained contract suite passed on 2026-08-29:

```sh
bash ./tests/validate-agent.sh
bash ./scripts/update-index.sh --check
git diff --check
```

`tests/validate-agent.sh` reported 138 passing tests and no failures after the
evidence, risk-rationale, review, identifier, diagram, discovery, and
append-only contracts were reconciled.

A separate read-only acceptance probe against the canonical Beryllium
implementation at
`65f6d895a2007e8e093582cc48726375fd23b563` found the embedded
`planning/implementation-plan.md` threat model,
`planning/pathfinder-evidence.md` threat-model delta, and
`pathfinder/docs/security-and-limits.md`. Project-wide discovery also found
maintained security and review material in registered research and review
components while excluding
`component://osr-claude/sources/restricted-microsoft/`.

The custom agent may run the maintained component checks in its allowlist.
`git diff --check` remains an outer maintainer check.

The implementation commit is `87ca820`. The current branch adds only this
`origin` backup handoff update over that validated implementation.

## Known limitations

- Project-wide discovery operates over registered committed snapshots. Any
  approved dirty state must remain a separately named and hashed overlay.
- A first real engagement has not been run; the implementation is validated
  with synthetic packages and read-only discovery probes.
- Discovery intentionally excludes source archives, generated HTML,
  dependency trees, build output, and test fixtures from the candidate
  inventory. Those sources remain available in later evidence tiers when
  explicitly relevant.
- The maintained scripts require Bash 4 or later, GNU userland, Git, and
  Graphviz `dot`.
- Promotion, risk acceptance, model approval, and assurance claims remain
  responsible-human gates even if structural validation succeeds.

## Restartable next action

From the `threat-modeler/` repository, start a fresh Copilot CLI session, run
`/agent threat-modeler`, select one registered target or the project-wide
snapshot, and verify that the agent presents discovery candidates before it
offers the review/create mode gate. Do not begin a substantive model package
unless that engagement is intended.
