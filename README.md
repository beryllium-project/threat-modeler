# Beryllium threat modeler

This independent component creates and reviews evidence-bound threat models for
registered Beryllium component snapshots. Invoke the user-facing agent with:

```text
/agent threat-modeler
```

For repository maintenance, validation, and explicitly authorized commit and
push operations, use:

```text
/agent threat-model-maintainer
```

The repository also registers a hidden `threat-modeler-owner` for exact
single-request Project Manager dispatch. It is model-invocable but not
user-invocable; do not use it as an interactive maintenance or
threat-modeling entry point.

The agent discovers existing threat and security material before asking the
user to choose one of three modes:

- review an existing model;
- review an existing model and draft a successor;
- create a model from design and assurance evidence.

It then freezes an exact clean revision or explicitly approved named dirty
state, allocates a `TM-YYYYMMDD-NNN` package using UTC with initial
distribution `private`, applies the Beryllium hybrid threat-modeling method,
obtains an independent write-disabled model review, renders diagrams, and
records a restartable handoff.

## Safety boundary

Targets are limited to registered Beryllium components or a project-wide
snapshot composed only of registered components. Targets, sibling
repositories, parent coordination artifacts, user-supplied files, and web
content are read-only, untrusted evidence.

The threat-modeling agent writes only in this repository. It never executes,
builds, tests, imports, or installs target content. It uses only the maintained
local helper allowlist defined in `.github/copilot-instructions.md` and the
single Project Manager tasking resolver described under
`## Project Manager startup`. Public research is performed through the web
tool using generic public-safe terms.

The separate maintainer profile can edit and validate this repository and,
when explicitly authorized, stage, commit, and push its changes. It cannot
modify registered targets, sibling repositories, or the parent workspace, or
execute their content apart from that resolver.

`origin` is the public `beryllium-project/threat-modeler` repository
(`PMD-20261012-002`), so every push publishes. Before any push to a public
remote, public repository creation, visibility change, or public release,
pull-request, issue, or wiki text, the shared Beryllium publication gate runs
first (`PMD-20261108-001`). `check publication gate` loads the user-level
`beryllium-publication-gate` skill; the maintainer runs the gate commands,
and the orchestrator and hidden owner never do. The `## Publication gate`
sections of `.github/copilot-instructions.md` and `AGENT-INTERFACE.md` state
the procedure.

The hidden owner has a narrower boundary. A dispatch binds one directly
assigned PMR to the exact Project Manager commit, request blob, tasking SOT
SHA-256, component, expected branch and pre-edit HEAD, selected request row,
and authorized paths. The profile is pinned to `claude-opus-5.5` with
invocation defaults `max` and `long_context`, requires a clean sole-writer
state, and fails closed on any mismatch or unresolved gate. It has no
interactive, delegation, web, or threat-modeling capability.

Its live `OWNER_AGENT_RESPONSE_V1` uses the exact structured Project Manager
schema and the states `progress`, `needs_human`, `completed`, `partial`,
`blocked`, and `refused`; push is always null. `progress` is live-only and
write-free, while `completed` requires exact work, a committed handoff
checkpoint, a clean repository, and `verify_return`. Durable handoff results
use only `completed`, `partial`, `blocked`, `needs_human`, `refused`, and
`information`.

Never access or copy
`component://osr-claude/sources/restricted-microsoft/`.

## Project Manager startup

At session start, before resolving any target, sibling, workspace, or
component path or running Project Manager tasking discovery, an ordinary
session and both user-facing profiles read the current `workspace://SOT.md`,
hash it with `bash ./scripts/readonly-inspect.sh hash-file workspace SOT.md`,
and compare the digest with the `Global startup/status SHA-256` pinned in the
generated Project Manager tasking view. An absent anchor, a failed helper, a
missing pinned digest, or a mismatch stops startup until the Project Manager
regenerates its views (`PMD-20260929-003`). The
`## Workspace startup anchor` sections of `.github/copilot-instructions.md`
and `AGENT-INTERFACE.md` state the procedure.

After that check, in an ordinary session and in both user-facing profiles,
`check Project Manager tasking` runs exactly this command from this
repository's root, the registered logical workspace entry
(`PMD-20260915-008`):

```sh
bash "${PWD%/*}/project-manager/scripts/project-tasking.sh" resolve .
```

It is the sole permitted sibling command: read-only startup discovery outside
any threat-model package, not target execution, and not authorization. If the
resolver is absent or fails, the session stops; it never falls back to session
history, a task/todo database, background agents, prior chat, or memory. The
hidden owner and the specialists never run it. The
`## Project Manager startup discovery` sections of
`.github/copilot-instructions.md` and `AGENT-INTERFACE.md` state the
contract.

## Local requirements

The maintained helpers target the Beryllium Linux workstation environment and
require:

- Bash 4 or later;
- Git and GNU userland tools including `sed`, `awk`, `find`, `sort`, `cmp`,
  and `sha256sum`;
- Graphviz `dot` for SVG rendering and, when requested, PNG rendering.

The renderer strips Graphviz's version-only generator comment before writing
SVG, while retaining byte comparison for material layout changes. Missing
tools are reported as hard validation limitations; the agent never installs
them implicitly.

## Model method

Each complete model covers:

- system boundary and lifecycle;
- security objectives and protected assets;
- actors and capabilities;
- trusted computing base and dependencies;
- components, interfaces, entry points, data and control flows, and trust
  boundaries;
- STRIDE threats mapped to concrete surfaces;
- abuse cases and attack trees;
- assumptions, non-goals, controls, mitigations, and verification;
- inherent and residual 5x5 likelihood-impact risk with rationale and
  confidence;
- a coverage matrix.

Material statements are labeled `Established`, `Inferred`, `Proposed`, or
`Unknown`. Missing design facts remain unknown; blocking gaps return to the
user.

## Durable packages

```text
models/TM-YYYYMMDD-NNN-short-name/
  scope.md
  discovery.md
  threat-model.md
  review.md
  evidence-ledger.md
  search-log.md
  open-questions.md
  inaccessible-resources.md
  source-discoveries.md
  publication-checklist.md
  HANDOFF.md
  iterations/
    MODEL-ITERATION-NNN.md
    REVIEW-ITERATION-NNN.md
  diagrams/
    *.dot
    svg/*.svg
    png/*.png  # optional generated derivatives
```

Markdown is normative overall. Graphviz DOT is the normative diagram source;
SVG and optional PNG are generated. Current projections identify the latest
append-only model and review iterations. Evidence and activity corrections
append superseding records rather than rewriting history.

Package distribution records responsible-human approval state, not
confidentiality or repository visibility (`PMD-20261116-002`). Every package
starts `private`, meaning that no responsible human has promoted it;
promotion to `internal` or `public-candidate` requires a complete
responsible-human `HUMAN-PROMOTION-NNN` record. Because `origin` is public,
packages of any distribution may be pushed to it, and the push publishes
them. Each push still passes the publication gate and needs the responsible
human's explicit same-turn confirmation. A push neither requires nor implies
promotion and changes no distribution field. Evidence `Sensitivity` and
`Redistribution` labels keep their meaning, and the `Handling: private` label
of `THREAT-MODEL-RUN-COMPARISON-20260906.md` likewise records approval state.
The agent never grants risk acceptance, exception approval, review approval,
acceptance, sign-off, licensing, publication, release, formal verification,
or hardware validation.

### PNG diagram derivatives

Enable PNG alongside SVG for one package through the maintained renderer:

```sh
bash ./scripts/render-diagrams.sh --png models/TM-YYYYMMDD-NNN-short-name
bash ./scripts/render-diagrams.sh --check models/TM-YYYYMMDD-NNN-short-name
```

SVG-only packages retain the default behavior. Once `diagrams/png/` exists,
normal rendering and checking maintain both formats, including through package
completion validation. Missing or stale enabled PNGs fail checking. Check mode
does not create the output directory or enable PNG implicitly.

PNG is an optional presentation derivative, not new model evidence or a change
to normative DOT. Do not hand-edit either generated format. Adding derivatives
to a paused run does not resume substantive analysis or permit modifying its
frozen baseline.

## Maintained commands

Repository checks:

```sh
bash ./tests/validate-agent.sh --agents-only
bash ./tests/validate-agent.sh
bash ./scripts/update-index.sh --check
git diff --check
```

Use `--agents-only` for the agent-profile and specialist tool/boundary contract
without reading model packages or checking their index, including during a
blind engagement. Specialists use explicit read/search tool names; only
`threat-research` also requests general web search and URL retrieval. A fresh
runtime probe must confirm those capabilities and the absence of
write/execute/delegation tools; the static contract check does not prove
runtime tool exposure. See `AGENT-INTERFACE.md`.

If fresh specialists still receive the old tool set after a profile edit,
reload the CLI with `/restart` and repeat the capability probe. Until the
required tools are actually exposed, the affected phase remains blocked; do
not substitute wildcard permissions or a full-tool agent.

Package operations are documented in
`.github/skills/beryllium-threat-modeling/SKILL.md`. The threat-modeler profile
may use only the maintained scripts listed in its execution allowlist and the
Project Manager tasking resolver. The threat-model-maintainer profile may run
repository checks such as `git diff --check`, run the publication-gate
commands and the Project Manager tasking resolver, and perform explicitly
authorized Git delivery.

For the hidden owner, `tests/validate-agent.sh` is the only maintained
executable. Its remaining execution authority is limited to narrow local Git
inspection, `git diff --check`, exact-path staging, and validated local work
and return commits. It records a structured `## Project Manager return` in
`HANDOFF.md`, emits the matching structured `OWNER_AGENT_RESPONSE_V1`, and
never pushes.

## Current assurance wording

Beryllium is accepted through R7. R8-H0 is a committed candidate and is not
accepted. K3 hardware is `NOT RUN`. Helium is a review-and-test proof of
concept, not a formally verified system and not hardware validated. Selected
Helium C properties are machine-checked by CBMC only within their stated
source, property, and tool boundary.
