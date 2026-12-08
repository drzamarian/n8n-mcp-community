# Changelog

All notable changes to this project will be documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and releases use
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.5] - Frozen release candidate

Version 0.3.5 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

Versions 0.3.3 and 0.3.4 were tagged but never published. This version ships
the same runtime.

### Security

- The MCPB signing identity is rotated. The previous private keys were lost in
  a disk failure before 0.3.4 could be signed. They were not disclosed, and
  bundles signed for 0.3.2 and earlier still verify against the chain pinned in
  their own release commits. SHA-256 of each DER certificate:
  - Trust anchor: `2daa9ff0eb7b808032382225f213fbf341b81dd2976ea8ea097c21c00ff0de5f`
    becomes `346ac09703500c0a171ee501c7c40fb3f96cae485cb2f2f96717edff838bcbf3`.
  - Signing certificate: `f636afa4026a3706f8a2091248919f49b4daaafb086fe85df0853cde714eb3e4`
    becomes `42020a2e28d4e630a4cd4742369e18b20169fac23ef1a4d2955e34a75801016c`.

## [0.3.4] - Frozen release candidate

Version 0.3.4 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

Version 0.3.3 was tagged but never published. This version ships the same
runtime.

### Fixed

- The release workflow waits up to 15 minutes for the published npm version
  and polls the registry version document directly. The 0.3.2 publication
  stopped after npm accepted the package because the two-minute `npm view`
  wait expired, which left the MCP Registry and the GitHub Release unpublished.

## [0.3.3] - Frozen release candidate

Version 0.3.3 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Security

- Transitive runtime dependencies are refreshed to clear their npm audit
  findings: `hono` 4.13.23, `@hono/node-server` 2.1.11, `body-parser` 2.4.0,
  `fast-uri` 3.1.9, `ip-address` 10.7.7, `qs` 6.17.1, and `cross-spawn` 7.1.2.
  `@modelcontextprotocol/sdk` moves to 1.32.2.
- `zod` moves from 3.25.76 to 4.6.7, the only line that fixes
  GHSA-mrhx-c7xc-m3w5. The production, complete, and real-consumer audits
  report zero findings again.

### Changed

- Development tooling is updated: `eslint` 10.16.0, `typescript-eslint` 8.74.0,
  `prettier` 3.10.1, `globals` 17.14.0, and `@types/node` 22.20.7. The approved
  dependency inventory grows by one development package,
  `@isaacs/nonrecursive-glob-match` 1.1.0 (BlueOak-1.0.0), required by
  `minimatch` 11.
- Workflow actions are repinned to `actions/setup-node` v7.1.0,
  `actions/upload-artifact` v7.0.2, `actions/download-artifact` v8.0.2, and
  CodeQL init and analyze v4.38.3 on one commit. The reviewed release workflow
  hash is updated for the two artifact-action pins and the Node setup pin only.
- With zod 4 the MCP SDK generates tool schemas through zod's native JSON
  Schema output instead of `zod-to-json-schema`. The 44-tool, 5-resource, and
  4-prompt inventory, every field, type, description, and default are
  unchanged. The published schemas differ only by additive or equivalent
  keywords: integers state the safe-integer bounds as `maximum` (and one
  `minimum`), string-keyed records add `propertyNames`, open records publish
  `additionalProperties: {}` instead of `true`, and email and date-time
  strings add the `pattern` zod enforces. The approved tools/list digest is
  updated for exactly that difference.

## [0.3.2] - Frozen release candidate

Version 0.3.2 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Security

- The runtime now uses `@modelcontextprotocol/sdk` 1.32.1, which removes the
  vulnerable `1.30.0` release identified by GHSA-6qxp-vccf-f47h.
- The resolved Express dependency is now 5.3.0 and uses `proxy-addr` 2.0.8,
  clearing GHSA-jqcg-44mw-7w3h from both production and complete npm audits.
- Runtime SBOM generation now derives its inventory from every production
  lockfile path and rejects omissions, including packages that npm also sees
  through a development path.

### Changed

- `typescript-eslint` is updated to 8.71.2. This maintenance release does not
  change the public 44-tool, 5-resource, and 4-prompt MCP contract.

## [0.3.1] - Frozen release candidate

Version 0.3.1 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Security

- The reviewed runtime lock graph now resolves patched `fast-uri`, `hono`,
  `ip-address`, and `qs` releases, clearing the complete npm production audit
  instead of applying the incomplete package-by-package Dependabot proposals.
- CodeQL initialization and analysis now use the same immutable v4.38.2 commit,
  avoiding mixed-version workflow failures.
- The release toolchain no longer loads the vulnerable, unfixed `node-forge`
  dependency pulled by the upstream MCPB CLI. It validates the pinned official
  v0.4 schema, creates and extracts bounded canonical ZIPs locally, and keeps
  CMS signing and verification on OpenSSL.

### Changed

- Current compatible development releases of `@types/node`, ESLint, `globals`,
  Prettier, `typescript-eslint`, and `yaml` keep the verification toolchain
  current without changing the public 44-tool MCP contract.

## [0.3.0] - Frozen release candidate

Version 0.3.0 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Removed

- **Breaking input-schema change:** `n8n_audit_generate` no longer publishes or
  accepts `daysAbandonedWorkflow`. n8n Community 2.30.x stores that request
  override in a legacy setting while the reporter reads typed instance
  configuration, so the input could not reliably change the audit. Normal MCP
  clients refresh the smaller schema after reconnecting; raw callers must stop
  sending the removed field, omit empty category arrays, and deduplicate category
  names. This incompatible `0.x` change is released as a new minor version.

### Changed

- `n8n_audit_generate` now publishes truthful read-only and idempotent safety
  hints while retaining the conservative unsafe authorization gate for its
  sensitive instance-wide report. It makes one request, accepts 1–5 unique
  categories, treats n8n's empty-array clean result as an empty report, and
  accepts nullable version metadata from n8n's version feed. It fails
  explicitly instead of returning a partial audit when sanitizer or final
  256 KiB result limits are exceeded; multi-category callers can retry with
  fewer categories, while single-category callers can review the full report in
  n8n.
- Sanitized read results now distinguish content redaction from size reduction.
  Audit reports use validated higher collection bounds within the same final
  256 KiB envelope, while ordinary read tools keep safe bounded projections.
- The generic 256 KiB ceiling now covers the complete serialized MCP result,
  including text and structured content. Large reads that previously fit only
  the text-side check now fail safely; already-applied mutations return a
  bounded success summary with `truncated=true` and `redacted=true`.
- Record parsing now preserves own `__proto__` keys through validation and
  rewrites prototype-like output keys safely. Workflow updates retain those
  graph entries instead of silently dropping them.
- Development dependency `globals` was updated from 17.8.0 to 17.9.0.

## [0.2.1] - Frozen release candidate

Version 0.2.1 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Changed

- Forty tool definitions now state their exact selector semantics, pagination
  behavior, authorization or configuration boundary, side effects, and return
  contract in shorter agent-facing language. The four definitions already
  rated 5.0 by Glama remain unchanged.
- The durable 44-tool definition matrix now checks parameter, authorization,
  configuration, return, annotation, and task-support invariants independently.
  Controlled mutations prove that every invariant rejects semantic drift.
- Execution-stop documentation now names every stoppable state and the
  terminal-race mapping. Health documentation now states the explicit opt-in
  required for remote plaintext HTTP.

## [0.2.0] - Frozen release candidate

Version 0.2.0 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Removed

- **Breaking input-schema change:** the 14 unsafe tools no longer publish or
  require the former `confirmation` input. Normal MCP clients refresh this
  schema when they reconnect; raw scripted callers must stop sending that
  field. This incompatible `0.x` change is released as a new minor version.

### Changed

- Selecting `N8N_MCP_MODE=unsafe` is now the complete server-side authorization
  gate for the 14 elevated tools. Strict mode separation, MCP safety
  annotations, n8n API permissions, input validation, and metadata-only mutation
  audit events remain.
- The README and client guides now use
  `npm install --global n8n-mcp-community@latest` as the primary installation
  path, with `npx` as the no-global-install alternative and exact version pins
  retained for audit and rollback.
- The README now follows a short landing-page flow: value, install, connect,
  proof, and deeper docs. Copyable commands and clear npm, npx, and MCPB paths
  replace the former release-review-first setup.
- The demo now shows installation, connection, and a useful Introspect finding
  with a clear fix. Its command uses `@latest`, and every frame uses synthetic
  data.
- Homebrew is listed as a planned CLI install channel. It remains separate from
  MCPB updates and is not yet available.

### Upgrade from 0.1.x

- Existing URL, API-key, and mode values do not change.
- Global npm users run the same install command again. Users who followed the
  0.1.x pinned npx guide must replace `n8n-mcp-community@0.1.4` in their client
  `args` with `n8n-mcp-community@latest` or `n8n-mcp-community@0.2.0`.
- Privately distributed MCPB files update manually: download and install the
  new signed bundle. The install guide also gives a remove-and-reinstall
  rollback path.
- Restart the MCP client after updating so it reloads `tools/list`. Custom code
  that calls unsafe tools as raw JSON must remove the old `confirmation` field.

## [0.1.4] - Frozen release candidate

Version 0.1.4 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Security

- `n8n_credentials_test` now consumes only the upstream success/error status
  and returns fixed public messages. Provider-supplied diagnostic text is never
  exposed because it can contain credential material or other sensitive data.

### Changed

- All 44 tool definitions now describe their specific side effects,
  authorization boundary, compatibility constraints, and return semantics in
  native-quality English.
- MCP destructive hints now distinguish five reviewed additive or
  non-destructive operations from destructive mutations without weakening the
  independent read-only, write, and unsafe authorization classes.
- A complete 44-tool definition matrix binds the final `tools/list` surface to
  the documented operation classes, annotations, authorization requirements,
  return contracts, and tool-specific semantics. Controlled synthetic
  mutations prove that every matrix invariant can fail.
- The README now includes the Glama score badge used by MCP directory listings.

## [0.1.3] - Frozen release candidate

Version 0.1.3 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Security

- MCP SDK 1.30.0 now permits the patched `@hono/node-server` 2.x line in a
  clean standalone downstream install, so the temporary package-root override
  is removed. The no-override consumer gate now rejects every non-zero
  production audit and every `@hono/node-server` release below 2.0.5 or outside
  major version 2.
- Published 0.1.2 installations remain pinned to MCP SDK 1.29.0 and do not gain
  this corrected downstream resolution. Its former clean-consumer closure path
  is superseded: upgrade to 0.1.3 only after npm, GitHub, and MCP Registry
  readbacks all verify that release.
- The reviewed lockfile resolves `fast-uri` 3.1.5 for
  [GHSA-7p8r-x3mc-p8w7](https://github.com/advisories/GHSA-7p8r-x3mc-p8w7)
  (high), `hono` 4.13.0 for
  [GHSA-8j4g-w8fx-2239](https://github.com/advisories/GHSA-8j4g-w8fx-2239)
  (moderate), and `ip-address` 10.4.0 for
  [GHSA-mwp4-54f8-5fhr](https://github.com/advisories/GHSA-mwp4-54f8-5fhr)
  (high),
  [GHSA-4xrf-jv44-h6hh](https://github.com/advisories/GHSA-4xrf-jv44-h6hh)
  (moderate), and
  [GHSA-22jq-vg5j-6vgg](https://github.com/advisories/GHSA-22jq-vg5j-6vgg)
  (moderate). Development-only `brace-expansion` 5.0.9 closes
  [GHSA-mh99-v99m-4gvg](https://github.com/advisories/GHSA-mh99-v99m-4gvg)
  and
  [GHSA-rgw5-rvv9-x895](https://github.com/advisories/GHSA-rgw5-rvv9-x895),
  both high severity.
- The published 0.1.2 MCPB vendors the earlier advisory-flagged lockfile and
  should be upgraded only after the 0.1.3 external readbacks agree. The npm
  tarball does not bundle transitives, so a fresh 0.1.2 npm install currently
  re-resolves the three runtime packages to patched releases; development-only
  `brace-expansion` is absent from that consumer graph. Its separate MCP SDK
  1.29.0 / `@hono/node-server` residual remains until the upgrade.

### Changed

- Downstream dependency verification now fails closed on any advisory instead
  of retaining the former exact 1.x backport exception.
- The public synthetic demo now renders 0.1.3 in every version-bearing frame;
  a version history anchored to the previous annotated release tag must extend
  without deletion or rewriting and use a unique GIF digest per release. It
  joins the frame-review, timing, dimension, transcript, and digest checks to
  reject a version-only bump that silently leaves the animation stale.

## [0.1.2] - Frozen release candidate

Version 0.1.2 is a frozen release candidate. Availability is established only
by matching npm provenance, GitHub Release assets and signatures, and MCP
Registry readbacks; this immutable entry is not rewritten after publication.

### Security

- The transitive `fast-uri` dependency is updated past
  GHSA-v2hh-gcrm-f6hx, and `@hono/node-server` is overridden to the patched
  2.x line for GHSA-frvp-7c67-39w9. The affected HTTP adapter is unused by
  this stdio-only server. The project and bundled MCPB trees audit clean, but
  npm does not inherit dependency-package overrides: a disposable downstream
  consumer resolves the reviewed 1.19.15 backport through MCP SDK 1.29.0.
  The gate accepts only the exact known advisory or a fully clean advisory
  readback while registry metadata converges, and closure still requires a clean
  no-override audit of the published 0.1.2 consumer.

### Changed

- All 44 MCP-visible tool definitions now state their specific purpose, safe
  usage boundary, named sibling alternatives, behavior, and return semantics.
- Every top-level input and output field now publishes a meaningful JSON Schema
  description, including the dedicated `n8n_introspect` result contract.
- Every generic tool now publishes its own required `data` result contract, and
  an exact normalized `tools/list` metadata fingerprint prevents semantic drift.
- Workflow create/update now express the two-number node position as a bounded
  homogeneous JSON Schema array. Runtime validation is unchanged, while Codex
  can expose both tools instead of rejecting the tuple-form `items` array.
- Fork pull requests use a complete keyless contributor gate. Only trusted
  maintainer pushes can authenticate and approve an exact artifact baseline.
- Installation documentation no longer treats a source-tree version as proof
  that npm, GitHub, signatures, provenance, or Registry publication occurred.
- Private Glama review captures are excluded from the public Git boundary.

## [0.1.1] - 2026-07-21

### Security

- npm publication is now exclusively GitHub OIDC trusted publishing: the
  v0.1.0 first-publish bootstrap token binding was removed from the release
  workflow, and the release policy fails closed on any npm token reference.

### Changed

- Documentation now describes the published state: the README leads with the
  pinned exact-version `npx` quick start, states up front that the safety
  modes are progressive rather than restrictive, and the installation,
  client, compatibility, and FAQ guides replace pre-release "planned"
  wording with the released routes.
- Release-asset links use the stable latest-release URL so documentation
  links remain valid across versions.

## [0.1.0] - 2026-07-20

### Added

- Secure stdio MCP runtime with exactly 44 tools, five resources, and four prompts.
- Three operation modes with exact confirmations for unsafe calls.
- Deterministic local Introspect engine v2 with 23 diagnostic rules.
- Strict Node 22/24 test, build, dependency-license, and package gates.
- Native-English public documentation and complete tool reference.
- Embedded synthetic terminal demonstration with a packaged transcript and an
  automated orphan-asset documentation gate.

- Optional `doctor` floor-compatibility probe behind `N8N_MCP_DOCTOR_PROBE=1`:
  two bounded single-item reads diagnose `floor_compatible`,
  `below_floor_indicators`, or `inconclusive` without claiming a remote version.

### Changed

- Every confirmation-guarded tool now documents its exact required confirmation
  phrase (for example `DELETE <workflowId>`) directly in the `confirmation`
  field description, derived from the tool's own confirmation function so the
  documented and enforced phrases can never drift. The phrase is discoverable in
  the tool schema an MCP client sees, yet is still never echoed back on a
  mismatch, so the deliberate-action guard is preserved.

### Fixed

- Redact URL userinfo credentials, cookie and session values, suffixed secret
  keys, and complete quoted multi-word secrets in strings.
- Reject API keys that are illegal HTTP header values at configuration load and
  keep request-construction failures value-free.
- Validate surgical node updates against per-field type contracts and
  re-validate the mutated node before any write reaches n8n.
- Stop re-validating trusted server round-trip data under caller input rules so
  workflows with large or prototype-keyed upstream data remain updatable.
- Reject out-of-bounds array indexes in update paths instead of fabricating
  sparse null elements.
- Exclude pinned data from workflow-diff and introspect reads, and fail before
  writing when an instance omits workflow version identity.
- Distinguish below-floor endpoint absence from retention pruning in
  version-history errors and add version-floor guidance to floor-marker 404s.
- Tolerate name-only credential references in usage scans and expose value-free
  coverage counts instead of aborting.
- Report over-cap successful mutations as truncated successes, derive
  execution-stop outcomes from the validated upstream body, and preserve
  completed credential-test outcomes by truncating over-long diagnostics.
- Map upstream response-shape mismatches to a stable `upstream_shape_mismatch`
  code without exposing schema internals.
- Emit stable, secret-free configuration reason codes aligned with `doctor`
  guidance, and end broken-stdio sessions with one structured stderr line.
- Count literal secrets in canonical `{name, value}` parameter entries and
  recognize core entry nodes without "trigger" in their type names.
- Authenticate artifact-baseline approval receipts with an operator-held HMAC
  key, bind `server.json` and SBOM digests to the reviewed baseline, verify the
  MCPB dependency file count, and pin gitleaks and npm versions in CI.
- Remove private identifiers from the public-language gate, scan the gate
  itself, and align registry metadata with the HTTP(S) connection contract.

- Report all mutable node execution-behavior fields in value-free workflow
  diffs instead of silently omitting nine supported fields, while normalizing
  absent and explicit `false` default-false flags.
- Validate the real n8n invitation response, report truthful delivery metadata,
  and keep capability-bearing invitation URLs out of MCP output.
- Invoke npm, npx-compatible execution, and MCPB through JavaScript entrypoints
  so package, audit, baseline, and bundle gates remain shell-free and portable
  on Windows and Corepack-managed layouts.
- Encode every valid email selector as one RFC 3986-safe path segment, including
  apostrophe-containing addresses accepted by the public input contract.
- Reject retained workflow snapshots whose returned version identity differs
  from either selector requested by the workflow-diff tool.
- Publish every tool input and output schema fully inline. Reusing one Zod
  instance across two properties of the same tool previously emitted
  intra-schema `$ref` pointers that not every MCP client resolves.

### Security

- Same-origin Public API client with redirect rejection, timeouts, body limits,
  boundary validation, output redaction, and zero-request policy denial.
- Official documentation URLs and validated Introspect identifiers survive
  output sanitization. Untrusted values that merely look similar stay redacted.
- All 23 Introspect rule identifiers come from one closed list. Long workflow
  identifiers receive bounded hash suffixes so distinct findings stay distinct.
- Introspect detects stored non-positive node type versions and keeps partial
  reports within their output budget after synchronizing disclosed findings.
- Git ignores and index checks reject every `.env*` form and transient npm or
  MCPB artifact. Only fixed public CA slots may appear during an active release
  transition.
- Executable metadata gates protect the private-to-public transition. Semgrep
  rules are pinned to an exact commit instead of a mutable remote alias.
- Changelog anchors handle prerelease versions, both release-verification layers
  enforce fixed certificate paths, and a real `private: false` package survives
  pack and install.
- Public certificates must be regular files. CI pins exact runners and Node
  versions for Linux, macOS, and Windows.
- Explicit rejection tests for inconsistent package/signing states, an isolated
  empty-cache public-package round trip, package-derived Markdown scan coverage,
  and a SemVer-constrained unpublished-candidate anchor.
- Artifact receipts are required only for a publishable `private: false`
  candidate. Private development remains fully automated, while an absent or
  stale receipt still blocks the actual release transition.
- Public-boundary verification now rejects shallow checkouts and scans every
  changed path in the complete ancestry reachable from `HEAD` and all locally
  available refs. Deleted SDDs, private-development receipts, local context,
  credentials, keys, and generated release artifacts cannot survive in that
  publishable history; authenticated public release receipts remain supported.

[Unreleased]: #unreleased
[0.3.5]: #035---frozen-release-candidate
[0.3.4]: #034---frozen-release-candidate
[0.3.3]: #033---frozen-release-candidate
[0.3.2]: #032---frozen-release-candidate
[0.3.1]: #031---frozen-release-candidate
[0.3.0]: #030---frozen-release-candidate
[0.2.1]: #021---frozen-release-candidate
[0.2.0]: #020---frozen-release-candidate
[0.1.4]: #014---frozen-release-candidate
[0.1.3]: #013---frozen-release-candidate
[0.1.2]: #012---frozen-release-candidate
[0.1.1]: https://github.com/drzamarian/n8n-mcp-community/releases/tag/v0.1.1
[0.1.0]: https://github.com/drzamarian/n8n-mcp-community/releases/tag/v0.1.0
