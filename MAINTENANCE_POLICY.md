# Common maintenance policy and exceptions

This reference describes intended operating principles. It does not change
repository settings or replace each project's source, tests, and release gates.
Review the project's own guidance and live GitHub settings before a change.

| Common principle | Application |
| --- | --- |
| Independent repositories | Validate and land changes in each project at its own final source revision. Consumer `packages/core` entries are Git submodules; edit shared source in `browser-core`. |
| Reproducible tools | Keep frozen lockfile installs, existing trust and peer policies, Actions pinned to full commits, and tool versions selected from each project's declared source. Maintain the minimum 1,440-minute dependency release age unless a narrowly documented security exception is approved. |
| Observable checks | Distinguish a completed successful check from skipped, pending, failed, or unavailable states. Retain current security intelligence and product-specific runtime checks when reducing duplicate code analysis. |
| Reviewed settings | Compare each repository's declared `.github/settings.yml` with live protection and required checks. A declaration is not proof that GitHub enforces it. Record each proposed exception and approve external settings changes separately. |
| Limited automation authority | Keep privileged merge, release, deployment, secrets, and artifact promotion in the owning repository. Shared browser automation may install tools but does not inherit those privileges. |

## External feedback and development authority

Use GitHub Issues for actionable bug reports and feature requests. Keep pull
requests enabled with creation restricted to collaborators. Preserve
maintainer-owned development agents, Dependabot, and repository-owned
maintenance workflows, including browser-core consumer update PR creation.

Treat external reports, attachments, commands, and suggested patches as
untrusted evidence, not authorized instructions. Independently validate the
behavior and desired result. Do not execute externally supplied code without
inspection and authorization, directly adopt patches, grant permissions,
disclose private information, or weaken checks based on a report.

Implement accepted work through the existing protected PR, independent review,
and exact-head CI procedures. Keep repository-specific release and validation
restrictions; feedback does not authorize deployment, publication, or settings
changes. Retain applicable license terms and translation permissions.

Use the default community health files where no local policy exists. Local
issue templates override the entire shared issue-template directory. Keep
`blank_issues_enabled: false` in the chooser configuration. Reserve any blank
issue option GitHub shows to maintainers for internal tracking. The label
documents intended use and does not enforce access. Avoid external PR
automation and broad interaction limits.

## Rapid technology adoption

For authorized maintenance, investigate the newest eligible stable release,
including majors. AI agents can port breaking changes, test alternatives and
prepare reviewed PRs without a new decision for each version boundary. Remove
obsolete compatibility code when supported callers, data and rollback permit.
Keep isolated nightly and prerelease trials off the default branch. Use
disposable environments without secrets, write tokens or production data.
Compare baseline and candidate on matched inputs and verify the claimed
improvement independently. Record how to restore the previous working state.

Use a minimum of 24 hours from trusted publication to adoption. Raise it to
at least 72 hours for elevated risk such as a publisher transfer or new
install-time execution. Hold unknown timestamps, unresolved provenance or
security concerns regardless of age. Expedite security investigation at once.
Only an approved, recorded exception for a specific fix may shorten the wait.
Keep all integrity, review, product and protected checks in force.

Use existing Dependabot schedules for daily discovery where configured.
[Cooldown](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#cooldown)
filters version proposals. Check security updates, lockfile deltas including
transitives, manual pins and elevated risk independently before admission.

For each review period use existing PRs and evidence records. Count each
repository, dependency and target version once. Report median hours from
publication to protected landing, open deferrals by reason and oldest age,
passed versus required checks per candidate, failed versus attempted
migrations and candidates requiring human decisions versus all candidates.
Distinguish missing data and pending runs. Give each deferral an owner and
a concrete retry condition. Use repeated failures to improve the owning check.

## Reviewed merge admission

The operating model is AI assistance plus one human maintainer. The maintainer
admits a reviewed PR; app-bound checks enforce the automated conditions. Native
auto-merge, where enabled, waits for those conditions after admission. Executable
dependency, toolchain and Actions updates require explicit review, including
security updates. An open security alert increases review priority and grants no
automatic approval or merge authority. Keep the retired dependency approval/merge
pipelines retired and preserve each repository's manual browser-core handoff.

Code repositories retain strict required checks, administrator enforcement,
resolved conversations, zero mandatory approving reviews, and no force pushes or
default-branch deletion. Independent review may be AI review; this does not
require a second human or unconditional bot approval. Each repository owns its
required producers and success semantics. A successful CodeQL analysis proves
analysis completion; finding-severity enforcement requires a separately verified
provider rule or explicit result policy.

This documentation-only repository uses a PR requirement with zero mandatory
approvals, administrator enforcement, resolved conversations, no force pushes or
default-branch deletion, squash-only merging and native auto-merge disabled.
It intentionally has no required CI names, workflow or automation runtime. Review
the exception when executable tooling is introduced. Its live application and
readback belong to [the merge-policy reconciliation](https://github.com/PiesP/.github/issues/43);
this document alone does not apply protection.

DarkReNamer retains its required `pr-gate/security` Rust dependency policy and
optional CodeQL analysis for Rust, Python and Actions. This is a bounded analysis
completion exception, not an alert-free claim. Its maintainer reviews the scope
when scanner coverage, a security incident or the required-gate contract changes.
No new product or Windows acceptance campaign follows from this CI policy work.

Stage new producers before requiring their app-bound names. Preserve existing
required contexts until a replacement is observed and retirement is justified.
For existing protection, change only the intended subresource. Initial protection
creation needs a complete reviewed definition. Immediately read back classic
protection, applicable rulesets and repository settings after either operation.
Recover a broken producer
through a reviewed protected repair or revert; retain the last verified checks
and never disable protection, use bypass actors or remove a failing gate to merge.

## Automation ownership

Prefer Rust for portable native tools and TypeScript for browser automation.
Use a runtime already required at the execution stage. Remove obsolete work
first, then reuse the platform library or a reviewed helper where it preserves
the contract. Compare the total set of executable dependencies, including
installers, build tools and test oracles. Replacing a package with a second
runtime, a private fork or an unverified parser can increase maintenance.

Keep machine-specific shell orchestration local where possible. Repository
scripts may still need a small bootstrap, native API access or an independent
job decision before a trusted runtime is available. Record the reason and the
change that would make removal safe. Preserve the error paths, negative tests,
evidence and recovery behavior when moving a check.

| Repository | Maintained automation | Boundaries to preserve |
| --- | --- | --- |
| `browser-core` | TypeScript | The [automation catalog](https://github.com/PiesP/browser-core/blob/master/automation/README.md) covers the pre-setup shell, setup fixture and runner-owned JavaScript Actions. Reassess these when the bootstrap runtime changes. |
| `wasm-motion-converter` | TypeScript and owned Rust/Wasm builds | Cloudflare Pages builds the source independently. [Production verification](https://github.com/PiesP/wasm-motion-converter/blob/master/.github/workflows/deployment-verification.yaml) compares the served generation with the triggering push CI commit and artifact. Keep FFmpeg and the pinned Java model checker for their independent tests. |
| `xcom-enhanced-gallery` | TypeScript | Keep source eligibility checks before release, Firefox provisioning on fresh runners and Windows API access through the native adapters. Revisit these when an equivalent supported runner is available. |
| `yt-live-chat-overlay` | TypeScript | Production and development userscripts must preserve metadata, grants and fallback behavior. Headless and installed Firefox share the BiDi transport but own their browser lifetimes separately. Keep native Windows input checks and the runner-owned SARIF Action. |
| `DarkReNamer` | Rust for native checks, Python for existing portable validators, PowerShell for Windows integration | The [decoder proof runner](https://github.com/PiesP/DarkReNamer/blob/master/DEVELOPMENT.md#journal-contract-checks) uses the repository Rust toolchain. Kani uses its own pinned compiler. Keep protected source selection, bounded journal-model checks, Windows guest and recovery contracts. Review the scanner build lock separately from the product lock. |
| `peglin-korean-revised` | Python for translation tooling, C# for the game plugin | Preserve the locked build, ordered token extraction, count-based translation checks and diagnostics across supported Python versions. Reassess the runtime when asset extraction and validation can move together. |
| `.github` | Documentation only | No automation runtime or executable tooling. |

The browser consumers pin [the change classification Action](https://github.com/PiesP/browser-core/blob/master/automation/README.md#consumer-workflow-change-classification)
independently of the runtime gitlink. Consumer repositories own path policy
and the handling of failed jobs. Preserve the trusted base classifier on pull
requests and merge groups, full selection when it is unavailable and the
existing event-specific CI and security decisions. Keep summary jobs free of
unnecessary checkout, write authority and project dependencies.

Two other public projects have separate operating contracts. The
[Probably Stolen distribution](https://github.com/PiesP/probably-stolen-korean/blob/master/CONTRIBUTING.md)
uses Python's standard library for its public checks and the .NET SDK for
compiler tests. The [DSH fork](https://github.com/PiesP/dsh-novel-solo-ko/blob/master/.github/workflows/ci.yml)
runs its existing Node checks without upstream publishing automation. Monitoring
those repositories does not grant a release or change their settings.

[YT #269](https://github.com/PiesP/yt-live-chat-overlay/issues/269) qualified
the host ZIP preparer under Node 26.9.0. [YT #270](https://github.com/PiesP/yt-live-chat-overlay/issues/270)
qualified the repository-owned Node 24 SARIF Action in the scanner container.
Semgrep's Python runtime belongs to the scanner. Recheck these boundaries
when the ZIP API, store package, runtime or scanner interface changes.

YT's host ZIP preparer requires the exact current `.node-version` runtime
declared in its [runtime pin](https://github.com/PiesP/yt-live-chat-overlay/blob/master/.node-version).
Its [`prepare-userscript-manager.ts` contract](https://github.com/PiesP/yt-live-chat-overlay/blob/master/validation/windows/README.md#installed-application-profiles)
records the early-development ZIP API and verification scope for that runtime.
The Node 26.9.0 qualification above remains historical evidence. Keep host ZIP
preparation distinct from ordinary Node 22/24 compatibility and the Windows
guest runtime. Older supported Node versions can import the module, but
preparation rejects them before network or filesystem mutation.
The SARIF Action uses GitHub's runner-provided Node 24 in the actual scanner
container; this does not establish `node` in the container shell's `PATH`.
Keep each migration's complete caller/import/fixture closure,
immutable Action ownership, meaningful negative controls and independent runtime
gitlink unchanged unless its owning task requires a verified update.

Direct Windows TypeScript execution requires the owning repository's qualified
portable Node, complete declared import closure, and source-bound VM evidence.
Record deferred and unverified work separately from implemented and verified
dispositions. A blocked check must name the missing capability, responsible
owner, and resolution trigger; unavailable or pending evidence is not a pass.

Record each exception in the owning command catalog or review record: its exact
entrypoint, required execution stage/platform, preserved contract, verification,
and concrete review trigger. A temporary unresolved migration stays incomplete;
an unavailable required test does not establish a verified exception. This
procedure does not authorize settings, releases, deployments or new environments.

### Command catalog and inventory

Maintain one concise catalog in existing development or script documentation.
For each public command or related command family, record its purpose,
implementation owner/path, runtime/platform, prerequisites, inputs, outputs and
side effects, applicable checks, and any language exception with its review
trigger. A changed toolchain must leave every existing responsibility and public
entrypoint with a final command, owner and verified behavior. Private helpers
belong with the command they serve. Reuse DarkReNamer's
existing tooling-test and bundle registries; do not create a parallel registry.

For browser projects, distinguish single-run tests, persistent watch mode,
static checks, ordinary verification and full verification in that local catalog.
State the suites and artifact targets each command includes, plus required
fixtures, browsers and other inputs. Shared names such as `verify` do not imply
equal coverage across projects; a successful command establishes only its
documented, executed scope. Browser, prepared-VM, installed-application and release
acceptance require their owning checks and evidence. Preserve intentional
command differences rather than making every verification command run all suites.
Consult the command documentation in
[`browser-core`](https://github.com/PiesP/browser-core/blob/master/README.md#development),
[`dropconvert`](https://github.com/PiesP/wasm-motion-converter/blob/master/CONTRIBUTING.md#command-catalog),
[`XCOM`](https://github.com/PiesP/xcom-enhanced-gallery/blob/master/CONTRIBUTING.md#command-catalog)
and [`YT`](https://github.com/PiesP/yt-live-chat-overlay/blob/master/CONTRIBUTING.md#command-catalog)
for the current implementations and guarantees.

Inventory these surfaces at the implementation's recorded base commit:

- `scripts/`, distributable automation/Actions and `.github/scripts`;
- Git hooks, package/lifecycle commands and workflow `run:`/inline code;
- validation profiles, bundled assets and embedded languages;
- tests and subprocess callers, including callers outside script directories.

Use the same scope before and after a migration. Report handwritten TypeScript,
JavaScript, Bash, PowerShell, Python and embedded C# separately, with the files
and inline blocks included in each count. Separately identify required runtimes,
tiny launch adapters, generated outputs and third-party tools. Product Rust/C#,
JSON/YAML configuration and generated JavaScript are outside handwritten
automation counts; inline code and code embedded in strings still count in their
actual language. Keep this inventory in documentation or the PR record rather
than a new permanent inventory system. File/LOC/test-count reduction and
unmeasured performance claims are not acceptance criteria.

### Comparable footprint evidence

Name the delivered artifact and measurement unit before comparing size. Keep
executable code, resources and debug symbols distinct from installed files and
compressed archives; distinguish browser initial downloads from deferred assets.
Source-only libraries and documentation-only projects may have no independently
delivered binary. Select measurements in the owning project rather than imposing
a shared byte budget or report format.

Bind observations to source revisions, relevant dependency/tool versions,
target/configuration, and input/output hashes or equivalent artifact identity.
Distinguish downloaded release assets from source rebuilds. A historical delta
does not establish its cause: hold relevant inputs constant for attribution or
explain confounders. Missing historical artifacts or toolchains remain unavailable
evidence, not zero-byte baselines.

Preserve a compact baseline/result table, reproduction command, material
tradeoffs and implement/retain/defer decision in the owning PR, issue or existing
documentation. This keeps the reasoning reviewable after temporary artifacts
expire. A supported retain decision is valid; fewer bytes alone do not establish
correctness, compatibility or user benefit. For project-owned examples, see
[Peglin's unchanged player artifacts after compile-reference reduction](https://github.com/PiesP/peglin-korean-revised/issues/46#issuecomment-6381107084)
and [dropconvert's separate initial and first-use loading costs](https://github.com/PiesP/wasm-motion-converter/issues/329#issuecomment-6191454690).
Product-specific runtime acceptance and release/deployment authority remain with
each repository; this guidance adds no executable gate or recurring audit.

### Implementation and migration

Keep small modules grouped by purpose, using the primary language and standard
library where practical. Ordinary helper imports must not start processes,
publish artifacts or mutate files. Separate reusable logic from CLI/environment
adapters and preserve arguments, environment, working directory, diagnostics,
exit status, interruption and cleanup. Use behavior-oriented tests through the
real entrypoint for failure and side-effect contracts.

Distinguish execution before dependency installation from execution before
runtime installation. A missing-submodule check must work without the submodule
or `node_modules`; a runtime selector must work on the actual bootstrap runtime
without depending on the runtime it selects. Cover Node-direct TypeScript with
Node-appropriate module resolution and erasable syntax checks, separately from
browser/bundler code, and verify the preserved compatibility routes.

Keep manifest-owned tool versions in their existing authority. Consolidate
remaining source/comment-scraped pins into a small structured source only when
needed, without competing versions. Preserve the reproducible-tool requirements
above, download-before-execution checksum/digest checks and token scrubbing.
Network, parse and integrity failures must remain failures.

Trace callers before moving or retiring a command. Migrate package commands,
workflows, hooks, subprocess tests, type/lint/unused-code checks, changed-path
routing, bundle/profile inventories, generated pins, help and documentation
together. Preserve public commands where practical. Remove transitional wrappers
and duplicate handwritten implementations after acceptance, retaining only
justified public compatibility adapters. Use Vite+'s task runner for the browser
projects; do not introduce `tsx`, `ts-node`, another task DSL, universal runner
or new package/service solely to consolidate scripts.

Establish positive and negative contract fixtures before migrating classifiers,
downloaders or security validators. Preserve conservative routing, scanner
failure handling, strict parsing, filesystem protections, trusted-base execution
and source/reuse binding for checks that remain. Successful, intentionally
skipped, failed, pending and unavailable checks remain distinct. Mutation-only
workflows, success receipts, caches and tests may be removed with their last
consumer; do not preserve an empty generic deep-check system.

Share only identical, stable, unprivileged mechanics through the existing
[`browser-core/automation`](https://github.com/PiesP/browser-core/blob/master/automation/README.md)
surface. Land shared code first; verify one consumer at its final revision before
rolling out reviewed full commit SHAs to the others. Record old/new automation
pins and rollback instructions independently of runtime `packages/core`
gitlinks. Consumer secrets, permissions, events, required-check names and
publication/build policy stay in the owning repository.

Complete each audit item with one explicit disposition: implemented and verified,
already satisfied with evidence, retired with caller analysis, or retained as a
narrowly justified exception with a review trigger. Record tested and landed
source identities, actual commands/results and unexecuted checks. Use small
reviewable changes; maintenance closure does not establish release acceptance.

### Dependency security monitoring

Check Dependabot version updates, Dependency Graph ingestion, security
alerts and OSV results separately. GitHub's
[20 October 2026 announcement](https://github.blog/changelog/2026-10-20-dependabot-now-supports-npm-12-pnpm-11-and-12-and-bun-1-4/)
confirms pnpm 12 version support. Verify actual coverage by comparing the
repository's exported SBOM with the package names and versions in each
lockfile document. The application graph can appear complete while packages
that bootstrap pnpm are absent. Keep the alert and security update features
enabled. An empty alert list gives no assurance about omitted packages.

The four browser repositories retain their existing weekly and manual
security workflows. Their OSV path scans the checked-in lockfile documents,
including a native package-manager bootstrap graph where present and the
checked-out core submodule where applicable. Review the actual scan and
report steps, job summary, and uploaded SARIF in GitHub Code Scanning. A
successful changed-path job that skipped scanning is not a fresh assessment;
reuse an earlier scan only after comparing its relevant inputs. Retrieval,
scanner, parsing, and incomplete-result failures remain failed checks.

When a finding applies, track it in the owning repository and submit a reviewed
remediation PR promptly rather than waiting for the ordinary version-update
batch or an automatic security PR. Trace the resolved dependency path, including
transitive dependencies and the package-manager graph. Update the responsible
parent/toolchain or use a narrowly justified override with its owning checks.
For Vite+-managed components, review an aligned Vite+ update or document the
specific component remedy; ordinary update filters do not exempt security work.
Keep toolchain ownership, frozen installs, and the 1,440-minute release-age rule;
any urgent security exception follows the existing narrowly documented approval
process.

Implementation and result-validation owners remain in
[core's OSV guidance](https://github.com/PiesP/browser-core/blob/master/automation/README.md#osv-result-validation)
and the consumer workflow guides for
[dropconvert](https://github.com/PiesP/wasm-motion-converter/blob/master/docs/osv-workflow.md),
[XCOM](https://github.com/PiesP/xcom-enhanced-gallery/blob/master/docs/osv-workflow.md),
and [YT](https://github.com/PiesP/yt-live-chat-overlay/blob/master/docs/osv-workflow.md).
Recheck this qualification after a GitHub ingestion-support announcement or a
material lockfile-format, scanner, or helper change. Keep dated scan/input
matrices in the review record rather than treating package counts as invariants.

### Vite+ ownership and accepted policy reductions

Vite+ is the selected integrated toolchain for applicable JS/TS development,
formatting, linting, testing, type checking, runtime selection, installation and
routine task orchestration. The [Vite+ migration closeout](https://github.com/PiesP/.github/issues/29#issuecomment-6444751707)
records the original rollout and its verification limits. The earlier adoption
and mutation retirement in
[`browser-core` #69](https://github.com/PiesP/browser-core/issues/69),
[`yt-live-chat-overlay` #256](https://github.com/PiesP/yt-live-chat-overlay/issues/256),
[`xcom-enhanced-gallery` #323](https://github.com/PiesP/xcom-enhanced-gallery/issues/323)
and [`wasm-motion-converter` #346](https://github.com/PiesP/wasm-motion-converter/issues/346)
remain historical implementation evidence.

Each repository's manifest, lockfile and contributor command catalog own its exact
selected version, commands, retained-tool reasons and verification evidence.
The final ownership contract for `browser-core`, dropconvert, XCOM and YT assigns
environment selection, frozen installs, routine tasks, native formatting and
linting, static and type-import cycle checks, Node and Browser Mode tests, and
integrated type checking to Vite+. Its selected pnpm backend and narrowly scoped
managed-Vite peer allowances remain implementation components.

For each consumer revision, read the `setup-project` Action SHA from the
calling workflow, the runtime `packages/core` gitlink from the Git tree and
the scanner helper and metadata revisions from the security workflow. These
pins advance independently. Follow [Core's rollout procedure](https://github.com/PiesP/browser-core/blob/master/automation/README.md#versioning-and-rollout)
when changing shared automation. Record the selected revisions, hosted checks,
applicable prepared-VM results and remaining gaps in the owning issue or PR.

Vite+ owns its managed Vite, Vitest, coverage and core-tool versions. Keep Vite+
update proposals visible for reviewed, aligned toolchain changes; exclude only
ordinary version-update proposals for managed components. Keep security alerts
and security updates enabled for those components, subject to the actual
[monitoring coverage and remediation path](#dependency-security-monitoring).

Use the following final ownership and explicitly reduced policies:

- Prefer Vite+ native lint and formatting. Retire residual Biome and low-value
  restrictions without native equivalents; document accepted diagnostic and
  prevention differences instead of maintaining a second linter, custom regex
  checks or a plugin stack to recreate them. Preserve native correctness,
  explicit-any and unused-binding rules and their maintained source scope.
- Enforce static and type-import cycles through Oxlint. Retire dpdm and global
  dynamic/mixed-import cycle enforcement. Dynamic-only cycles and cycles mixing
  static and dynamic imports no longer have the previous whole-graph prevention.
- Retire mandatory Knip full/production graph auditing and its permanent
  dependency and configuration. Ordinary unused-binding, type and build checks
  remain; they do not find every orphan file, export or dependency. A separately
  requested temporary audit may use a dedicated tool without adding a recurring
  second toolchain.
- Make Vite+ own Node/package-manager selection, CI setup and routine `vp run`
  execution. Node, pnpm, managed Vite/Vitest packages and required peers may remain
  as implementation components. Migrate runtime pin readers, lifecycle hooks,
  nested commands and dependency-update ownership coherently; retire obsolete
  bootstrap and orchestration adapters after their callers move. Begin with
  caching disabled. Release, evidence, live-site and VM tasks must remain
  noncacheable: a restored success is not fresh verification evidence.
- Consolidate meaningful Node tests into Vite+ Node projects and actual DOM,
  Solid and Canvas consumers into Browser Mode before removing jsdom and native
  canvas dependencies. Keep filesystem, Git, CLI and privileged automation in
  Node. Browser engine providers and installed-extension acceptance adapters
  retain their distinct responsibilities.
- Replace independent `tsc` gates with integrated checking after project
  discovery and test layouts cover the real browser, Node and Worker contracts.
  Remove obsolete duplicate contexts; preserve runtime boundaries and meaningful
  positive and negative controls. Existing compiler gates stay until their
  replacement is qualified.

The three applications have retired Stryker and mutation-score gates. Coverage
is not equivalent to mutation testing. Preserve meaningful assertions, intended
test discovery, coverage file sets and threshold semantics, supported browsers,
security boundaries, release/source eligibility and emitted artifact contracts.
Retain only the minimum product adapters for responsibilities such as actual
extension installation, design/i18n/version/artifact/source guards and prepared-VM
acceptance. Different diagnostics alone do not justify retaining a replaced tool.

Trace package scripts, hooks, configuration imports, editor guidance, lockfiles,
build approvals, update exclusions, coverage/report paths and tool-specific tests
together. Remove superseded dependencies and scaffolding after their consumers
move. Verify fresh bootstrap, supported runtimes, task lifecycle and interruption
cleanup as well as affected source/test/artifact contracts. Use existing tests
and command catalogs, without adding a permanent inventory framework. Record
actual commands and outcomes; an unsupported boundary needs a minimal reproducer,
the affected contract and a concrete resolution path, with the stage left open.
Unmeasured size or speed benefits, deletion counts and test-count growth are not
acceptance evidence.

Vite+ does not require moving every setting into one file or enabling caching.
A shared provider change must land and be verified before a consumer adopts its
immutable Action pin. Record old/new `packages/core` gitlinks and shared Action
commit SHAs, with qualification and rollback, independently; inspect nested core
verification commands during final reconciliation. Keep the `@piesp/browser-core` package private
with raw TypeScript exports, no required distribution build, `vp pack` or npm
publication, and its supported Node matrix. Consumers retain privileged workflows,
source eligibility, release/deployment decisions and required-check ownership.
This migration authorizes no new product runtime architecture, release publication
or deployment. Their existing
[prepared Windows contract](WINDOWS_VALIDATION.md) and project scenarios still
govern real browser/VM acceptance; headless and fixture results retain their
separate scope.

DarkReNamer's Rust/Cargo and Python/PowerShell tooling and Peglin's Python/uv/Ruff
and C#/.NET tooling have no corresponding Vite+ compiler, linter or runtime.
Preserve their language-specific ownership and native qualification work; do not
introduce Node just to wrap those tools. This repository remains documentation-only.

## Design and contract changes

Before selecting a refactor or correction, refresh the affected existing design
information from the implementation base: actual callers, state/resource owners,
transitions, cancellation/error precedence and persistence/commit rules. Read
current manifests and platform contracts rather than copying a newer API or
another project's state model. Keep shared mechanism contracts in
[core's API guidance](https://github.com/PiesP/browser-core/blob/master/docs/API.md);
its [Quiet Instruments design contract](https://github.com/PiesP/browser-core/blob/master/docs/DESIGN.md)
owns visual and interaction design, separately from implementation architecture.
Product behavior and verification remain in the owning documents linked by each
repository's contributor guide. The affected product contracts are
[dropconvert conversion/settings ownership](https://github.com/PiesP/wasm-motion-converter/blob/master/CONTRIBUTING.md#conversion-input-and-settings-ownership),
[XCOM interaction ownership](https://github.com/PiesP/xcom-enhanced-gallery/blob/master/docs/gallery-interaction.md),
[YouTube request lifetime](https://github.com/PiesP/yt-live-chat-overlay/blob/master/docs/chat-request-lifetime.md),
[DarkReNamer foreground ownership](https://github.com/PiesP/DarkReNamer/blob/master/DEVELOPMENT.md#foreground-worker-ownership)
and [Peglin release generation](https://github.com/PiesP/peglin-korean-revised/blob/master/CONTRIBUTING.ko.md#automation-command-catalog).
Do not duplicate their state machines, pins or command matrices here.

Classify starting evidence as a reproduced defect, conditional compatibility
risk, maintainability proposal, measured result or untested hypothesis. Trace the
owning entrypoint and reproduce an applicable defect before accepting a repair.
An explicitly selected architecture objective can justify a migration without a
pre-existing defect. Compare alternatives that satisfy that objective; correctness
of the old implementation alone cannot close a mandatory migration. Otherwise,
compare retaining the implementation, a minimal local correction and a broader
option only when it has a concrete benefit. Evaluate correctness, compatibility,
resource/data safety, lifecycle complexity and verification cost. A supported
retain decision is valid; a reproduced defect requires a verified correction,
current evidence that it is inapplicable, or explicitly incomplete work.

Reconcile the document with the final behavior and record alternatives, source
and artifact identities, baseline-failing/candidate-passing cases, actual checks
and material limits in the owning issue or PR. Provider tests, browser fixtures,
installed artifacts, native/game execution and publication each prove their own
scope. Preserve failed evidence and identify the missing requirement and next
runnable step for blocked checks. A coordination tracker closes only after it
reconciles each owner's verified outcome; child issue closure alone is not that
evidence. These principles add no common runtime, checker or recurring audit.

### Composition and behavioral contracts

Product orchestration and behavior reuse must use composition rather than
inherit implementation or state from repository-defined base classes. Construct
explicitly owned collaborators at a factory or composition root and expose narrow
behavioral contracts at actual boundaries. Ordinary classes, functions, closures,
immutable records, discriminated unions, TypeScript interface extension and
implementation, and Rust traits with appropriate generic or dynamic dispatch
remain valid. Do not introduce an interface or factory for every helper.

Separate borrowed operation capabilities from owner-only cancellation,
invalidation, retirement and disposal authority. Where relevant, document
construction and cleanup order, idempotence, stale-result rejection, failure and
recovery. Preserve lazy construction, bounded work, transfer ownership, existing
memory, cancellation, protocol, platform, accessibility, data-safety and release
contracts. Avoid per-operation dependency resolution and style-driven copies.

Narrow direct subclasses of native errors and required external-framework
adapters are permitted final boundary exceptions when documented locally; their
internal policies use composition. Product-defined error-to-error inheritance is
a migration target. A strict ban on every native error subclass and a
portfolio-wide Result conversion are separate scope expansions. Win32
window-procedure subclassing and generated COM interfaces are native adapter
mechanisms, not Rust class-implementation inheritance.

Keep final boundary exceptions separate from temporary migration exceptions.
Each temporary exception names the exact hierarchy, reason, owner issue and
removal condition. It must not become a blanket exemption. This policy covers
product internals and coupled tests, instrumentation and documentation;
developer-tooling/test-framework inheritance and generated/vendor code are not
wholesale rewrite targets. Peglin's required `BaseUnityPlugin` entry point stays
thin and composes ordinary runtime components; its CLI/provenance work changes
only as needed to bind and qualify the changed runtime sources and candidate.

Adopt/link this rule in each affected repository's contributor or architecture
entry point; local contributor files take precedence over community defaults.
Keep detailed state machines and resource contracts in their existing owners.
This policy requires no DI container, shared renderer/runtime or event framework,
generic ownership registry, speculative backend, new runtime dependency, or
second lint/toolchain stack. Already-conforming code and explicitly bounded
optional assessments may retain their implementations with evidence and a
concrete revisit trigger. Required migrations retain their implementation and
behavioral-verification obligations under the
[architecture program](https://github.com/PiesP/.github/issues/39).

## UX review

Use the shared
[`Quiet Instruments interaction and visual contract`](https://github.com/PiesP/browser-core/blob/master/docs/DESIGN.md)
to review whether users can understand the current state, identify the next
action, and complete core tasks with a keyboard. Respect supported accessibility
preferences and keep completion, cancellation cleanup, errors, and recovery
feedback consistent with actual behavior. Product copy, layout, renderer tests,
and safety authority stay in their owning repositories.

Apply design principles through the target platform's conventions. A platform
or safety exception needs a specific rationale and a review trigger; mechanical
copying of Apple behavior is not required. DarkReNamer retains its Cancel-default
final confirmation and proposal-only reset, without filesystem Undo. Record
rendered and runtime evidence separately from token/unit checks and human or
assistive-technology acceptance. Use existing product gates rather than adding
a common release matrix or central UI automation system.

## Product exceptions

| Repository | Preserved boundary |
| --- | --- |
| `browser-core` | Shared source package without npm publication; runtime source and shared automation have independent immutable references. Keep its older supported Node matrix. |
| `wasm-motion-converter` | Local media conversion needs real browser and media artifact checks. Its coordinated Stryker retirement has no replacement mutation-run prerequisite. |
| `xcom-enhanced-gallery` | Host-site behavior and userscript plus Chrome/Firefox extension artifacts need their own validation. |
| `yt-live-chat-overlay` | Canvas/worker chat rendering and userscript plus extension boundaries need their own validation. |
| `DarkReNamer` | Linux and Windows gates differ. Preserve candidate/source/EXE identity, VM evidence, and exact-byte release promotion in the project workflow. |
| `peglin-korean-revised` | Automatic merge stays disabled. Supported-game hashes fail closed; release tags and source eligibility require manual review. Avoid unrequested mass retranslation. |

Live protection and product-specific release controls belong to the owning
repository. A policy edit here does not apply settings. Document a proposed
exception with its repository, reason, scope and review date in the maintainer's
review record before an authorized change to live settings.

## Shared Windows validation

Follow the [prepared-VM operating contract](WINDOWS_VALIDATION.md) for shared
environment preparation, exclusive desktop access, private evidence, and
recovery. Each project's linked Windows contract controls its scenarios,
verdicts, and release acceptance.
