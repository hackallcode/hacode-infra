# Contributing to `hacode.infra`

A walk-through of how work happens in this repo, written for someone
who's about to send a PR (and maybe send their LLM with it). Not a
checklist — read the prose, lean on the reasons.

## Branches and PRs

Every change reaches `master` through a pull request. There's no
exception for trivial doc tweaks or release commits — they all go
through the same flow, because it keeps `master` linear and gives
CI a chance to catch the surprises.

A branch carries exactly one logical change. When the PR merges, it
collapses to one commit on `master` via squash-merge — every
branch, every time, regardless of how many commits the branch
itself carries. Iterate freely while the PR is open (amend,
force-push, redo the description); the merge commit's subject
defaults to the PR title and its body to the PR description, so
those are the surfaces to polish when you're getting close to a
green CI.

Branches are named after what they do, with a type prefix that lines
up with the commit message: `feat/k8s-addons-cilium`,
`fix/k3s-node-ip`, `docs/contributing`. Release branches drop the
prefix — `release-v0.2.1` — mirroring the bare `release:` commit
prefix. Once the PR is merged, the branch is gone — pull master
locally before starting the next one so history stays clean.

A few don'ts:

- Don't push to `master`. If a fix is so urgent you'd want to, it's
  more important to get a green CI on a PR than to skip the loop.
- Don't force-push to `master`. Force-pushing your own feature
  branch is fine and expected (use a lease so you don't clobber a
  push you didn't see).
- Don't skip pre-commit / pre-push hooks. They're there for a
  reason; if one's wrong, fix the hook.

**If you're using an LLM to drive the branch**, also avoid
interactive rebase — it expects a human at the editor, which the
agent can't reliably drive, and a half-finished interactive rebase
is easy to lose. When commits need reshaping, soft-reset to the
base and recommit, or use a non-interactive `--onto`.

## Adding functionality

Before a new variable, task file or entrypoint goes in, the first
question isn't "does this work" — it's "does something here already
do it". This collection has grown a lot of knobs, and the overlapping
ones are the ones that hurt: two ways to the same end means an
operator has to know which is current, a reviewer has to hold both in
their head, and the pair drifts the moment one of them gets a fix.

So grep the role's `defaults/main.yml` and its task files for what
you're about to add, and read what turns up even when the name doesn't
match — the same job often hides under a different word. When
something close already exists, extending it usually beats parking a
parallel knob beside it: another key on an existing list entry,
another accepted value on an existing toggle, a wider `when:` on a
task that already runs.

When the new thing genuinely supersedes an older one, don't leave the
pair unexplained. Either drop the old knob in the same PR, or say in
its comment when each applies and which to reach for first.
`machine_yum_repos` gaining a `file:` key is the worked example: it
replaced `machine_dnf_excludes: ["almalinux-release"]` as the way to
keep an in-house repo definition across upgrades, and the old knob's
comment now points at it.

The question applies to the whole diff, not just to variables — a
helper that duplicates one already in the role, a `when:` gate
restating one the importing file applies, a second place computing a
value the first one already registered.

**If you're using an LLM**, make this an explicit step in the prompt.
An agent handed a branch to finish reads the diff, not the file around
it, so it will hunt for hacks and missing tests and still ship a knob
that duplicates one three lines above.

## Commit messages

Subject lines follow Conventional Commits: `feat(scope):` for new
features, `fix(scope):` for bug fixes, `refactor(scope):` for
behaviour-preserving cleanups, `docs(scope):` for documentation,
`chore(scope):` for repo plumbing. Version bumps are the one
exception — they use a bare `release:` prefix, not `chore(release):`.

The subject is a single short sentence in the imperative. The body
covers *why*, in whatever amount of detail the change deserves —
the diff already shows *what*. Multi-paragraph bodies are welcome
when the rationale benefits from them; one-line commits are fine
when the subject already tells the whole story.

**If you're using an LLM to author or edit commits**, two extra
constraints:

- Drop the `Co-Authored-By:` trailer it adds by default. Commits
  should read as the maintainer's own work.
- Don't let it summarise what the diff already shows. Lines like
  "docs / CHANGELOG / README updated" or "added tests for …" are
  noise — the diff is the source of truth for *what*. The body
  earns its keep by explaining *why*.

## Code and comments

The bar for a comment is: would removing it confuse a future reader?
If the line under it is self-explanatory, the comment is dead weight
and should go. Restating what a task does, what a function returns,
what a variable holds — that's the kind of comment that piles up
and rots.

What's worth writing down: the reason a default is what it is, a
subtle edge case the code handles, a workaround for a bug in something
upstream, an invariant that isn't enforced by the type system.

The file that needs the most care is `roles/<name>/defaults/main.yml`
— those comments aren't internal notes, they're documentation an
operator reads when they wonder "what does this variable do." Treat
them like API docs. Concretely: every non-obvious default gets an
inline WHY-comment above it. A `# ===== <subrole> =====` block header
introduces a section; per-variable comments cover the rationale for
each value, edge cases, and any cross-variable constraints (e.g. "must
match the listener port in `_config`"). The exception is a small
cluster of variables whose names already tell the whole story —
`*_namespace: "default"`, `*_ingress_class_name: "nginx"` — where the
header comment is enough.

Comments in `defaults/main.yml` also have to *match the actual value
shape*. If the variable is a dict, describe the empty form as `{}`,
not `""`; a list as `[]`; a bool as `false`. A comment that says
"leave empty (`\"\"`)" next to a dict variable is worse than no
comment — it invites the wrong override. Same rule for any type
name the comment mentions: match the code.

Consistency within a file matters. Bullet lists that describe
siblings (per-addon teardown notes, per-role variable rows, etc.)
should use the same connective punctuation across every entry —
if the pattern is `**Name** — description`, don't slip in a
`**Name**: description` for one item. Same for blank-line spacing
between variable blocks: the file's own precedent is the guide.

Avoid commentary about who calls what or when it was added. That
context belongs in commit messages and PRs, not in code that lives
on forever.

YAML files are `.yml`, not `.yaml`. The project picked one and stuck
with it; mixing extensions makes globbing patterns and `find`
invocations annoying. Module names are fully qualified
(`ansible.builtin.copy`, not `copy`) — ansible-lint's production
profile enforces this and so should you.

## Documentation

Each role has its own README under `roles/<name>/`. Variables get
documented there in a small table; tasks get tags listed in another;
non-trivial examples live in code blocks. Keep the per-role READMEs
focused on that role — Galaxy badges, collection-wide install
instructions, project links all belong in the top-level README, never
duplicated per-role.

The `machine` role's subroles follow a pattern that's worth knowing
before you add a new one: an `_enabled` boolean toggle plus a list (or
dict) of items. If the list is empty by default and the task is a
no-op on empty input — `cron`, `disks`, `systemd_dropins` — the
toggle can default to `true`. Otherwise default it to `false` so
existing inventories don't suddenly start doing new things.

When a role exposes a customizable resource (Helm values, a
Kubernetes manifest spec, Ingress annotations, a sysctl set, an
nginx vhost block, etc.), expose the customization point via an
`_extra_*` knob that deep-merges over sensible defaults. The
canonical names are `_extra_values` for Helm-based addons
(cilium / longhorn / headlamp / ingress-nginx / cert-manager /
envoy-gateway all use this), and `_<thing>_extra_spec` for a raw
manifest spec merged by the role, e.g. `_proxy_extra_spec` on
envoy-gateway (merged into the EnvoyProxy `spec.provider.kubernetes`).
The role keeps its opinionated defaults; inventory
overrides on key conflicts via `combine(extra, recursive=true)`.
Operators then reach for the knob instead of forking the install
task to pin `resources`, change a timeout, or add a tolerated
annotation. Lock the fields the role's own assumptions depend on
(the data-plane Service `type`, the Helm `release_name`, the
GatewayClass `controllerName`), and document those in the knob's comment.

## CHANGELOG

The format is Keep-a-Changelog: one section per version with
`### Added`, `### Changed`, `### Fixed`, etc. as needed. For shipped
versions we keep entries short — one line per merged commit, with a
link to the commit so anyone can click through for the full story.
The shape is `` - `<scope>`: <subject> ([<short-sha>](<commit-url>)) ``
— short SHA both in the link label and at the tail of the URL path.
Long-form prose lives in commit messages and PR descriptions, not in
the changelog.

The `[Unreleased]` block at the top can hold longer entries while
work is in flight; when a release is cut, those collapse to the
one-line style.

Breaking changes go under `### Breaking changes`, the first section
of their version, so it's clear what to check before upgrading. Each
entry says what changed and what an existing inventory needs to do,
and keeps that instruction when the release collapses to one line.

**If you're using an LLM to edit the changelog**, watch for
duplicate `### Changed` (or `### Added`) headings under the same
release section — LLMs love to add a new heading next to an
existing one. Markdownlint rejects this; merge them into one
section instead.

## PR descriptions

The description is a short prose explanation of what changes and why
(with the occasional code block when it helps). Cross-reference
issues, prior PRs, or commit hashes when they motivate the change. If
there's a breaking move, name it in the description.

The **test plan doesn't go in the description**. Post it as a review
thread on the PR — a comment listing what you plan to run (or ran)
against the change, and resolve the thread before merge once each
item is verified. That way the plan behaves like a checklist someone
ticks through, not a static block that goes stale as the diff evolves
and leaves no trace of who confirmed what. Descriptions are read
after merge for context; threads are the place for state that only
matters while the PR is open.

**If you're using an LLM to open the PR**, drop the "Generated with
…" footer it adds by default. The description becomes the body of
the squash commit on `master`, so it has to read as the maintainer's
own work, same as a commit.

## Lint and CI

There's a single local gate: the `lint` make target. It runs
`yamllint`, `ansible-lint` against the production profile, and
`markdownlint` against every Markdown file in the tree. Running it
before pushing catches a lot — the same checks run on CI, so a
failure locally is a failure remotely.

For role behaviour, scenarios under `extensions/molecule/` cover
each role against four platforms (two RHEL-family, two Debian-
family). You'll usually want the per-scenario target while iterating
on a specific role; the all-scenario run is too slow for a tight
loop. Running CI on every push is fine, but it's polite to make a
reasonable effort locally first.

CI itself fans out into about thirty jobs per PR: a checks job, an
`ansible-lint` pass per supported `ansible-core` version, and one
molecule job per scenario. The whole run should stay within five
minutes. GitHub gives the account twenty jobs at a time and starts them
in matrix order, so the scenario list in `ci.yml` goes from the longest
to the shortest: put a new one where its duration belongs, and split a
scenario that outgrows four minutes. Transient flakes happen —
container registry timeouts, runner deaths, a TLS handshake that
fails on retry. Those can be re-queued without changing the diff.
Real regressions get a reproduction first; *then* a fix.

## Molecule

Each role has a scenario in `extensions/molecule/<role>/` with the
standard four files: `molecule.yml` (platforms and `group_vars`),
`prepare.yml` (bare-minimum host setup the role assumes is there),
`converge.yml` (run the role), `verify.yml` (assertions about the
end state).

When you add a new subrole or feature that's exercisable inside a
docker container — and most things are — extend the matching
scenario. The bar is a small fixture in `group_vars` and one or two
`failed_when:` assertions in `verify.yml`. Where a real install is
out of scope (a Helm chart that won't run in a privileged container,
say), an offline `helm template` smoke-test against the chart's
schema is the usual fall-back.

The platform matrix is intentional. Skipping a family ("we only run
on RHEL anyway") sets up a real-world surprise the day someone
points the role at a Debian box. Stick to all four unless a
scenario has a specific reason to deviate, and document the reason
in the scenario's `molecule.yml` header when it does.

## Releases

A release is its own PR on a branch named `release-vX.Y.Z`.
It bumps the version in `galaxy.yml`, promotes everything currently
under `[Unreleased]` into a dated section in the changelog, and
ships as a single `release: vX.Y.Z` commit. The PR runs through CI
just like any other change.

After the release PR merges, the version tag is pushed against the
merged commit on `master` — tagging the branch HEAD before merge
puts the tag on a commit that no longer exists. A matching GitHub
release follows, with notes copied from the changelog section so
the project's release page lines up with what's documented.

Versioning is SemVer. Patches (the `Z` bump) carry a focused fix
on top of a `X.Y.0`. Minor bumps batch features and any
behavioural changes that aren't strictly additive. A major bump is
reserved for `1.0` — until then, breaking changes ship in a minor
listed under `### Breaking changes` in the changelog.
