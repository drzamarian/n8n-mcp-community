# Maintainer release handoff

Publication is deliberately split so the MCPB signing key never enters GitHub,
GitHub Actions, npm, or the package. This procedure became active when the
maintainer approved the public signing identity, certificate chain, and
key-custody controls for v0.1.0; the tracked
`release/mcpb-signing-policy.json` is configured with the exact leaf
fingerprint and public trust-chain digests.

The verifier deliberately requires `package.private: true` during private
development. The reviewed v0.1.0 release transition set `private: false`,
activated the signing policy with the exact leaf fingerprint and public
trust-chain PEM digests, and contained those public PEM files on the same
commit that received the annotated release tag. No candidate tag created while
the private invariant is active can be reused as a release tag.

The only permitted public certificate paths are
`release/mcpb-trust-anchor.pem` and the sequential
`release/mcpb-intermediate-1.pem` through
`release/mcpb-intermediate-4.pem` slots named by the active policy. CA
certificates are public verification material, not signing secrets. Arbitrary
PEMs, private keys, certificate-store exports, and unused certificate slots
remain forbidden by the Git-index boundary gate.

The v0.3.5 release commit replaced the trust anchor and the signing certificate
after the original private keys were lost in a disk failure. A rotation is an
ordinary reviewed release transition: the new anchor, the policy digests, and
the artifact receipt land in one commit, and earlier tags keep the chain pinned
in their own commits.

## Stage 1: freeze the public release candidate

Private development candidates do not require a human artifact receipt. Their
normal gates still verify exact manifests, byte-reproducible artifacts, clean
installation, security scans, and source/package boundaries after every change.

### Review repository-only demo media

The README GIF stays in the repository and is deliberately excluded from npm
and MCPB artifacts. Its renderer requires Chrome or Chromium, `ffmpeg`, and
`gifsicle`; the command prints every detected version.

Run `npm run demo:check` to render into a temporary directory and compare the
bytes without changing the tracked GIF. Run `npm run demo:render` only when the
content intentionally changes: it overwrites `docs/assets/demo.gif`. Review all
11 frames, the timing, the transcript, and the final digest before accepting
the change. If the render was accidental, restore the tracked GIF with
`git restore docs/assets/demo.gif`.

Byte identity is proved only for the reviewed workstation and printed
toolchain. Fonts and media encoders are not portable enough to claim the same
bytes on every operating system. The committed digest and immutable history
bind the reviewed media even when a later release correctly reuses unchanged
GIF bytes.

Require the receipt only after all source audits are complete and the reviewed
release transition sets `package.private` to `false`, activates the signing
policy, and adds its public certificate chain. At that point, run
`npm run artifacts:baseline`, inspect every manifest/count/digest change, and
have the reviewer run `npm run artifacts:approve` from Walter's
repository-pinned local account and an interactive terminal. The command
displays the baseline diff and requires both exact digests before it writes a
receipt that binds the baseline to the public source tree. It cannot
self-approve in CI and does not regenerate the baseline.

For a publishable candidate, `npm run verify`, `check:package`, and `check:mcpb`
fail if the receipt is absent or stale. Commit the baseline, receipt, active
signing policy, public certificate chain, and final source together. Any later
source change requires a new release review; ordinary private development does
not.

`package.private` controls whether npm may publish the package; it is not
publication evidence. `package.releaseState: "candidate"` is an immutable build
guard for the exact reviewed bytes, not a mutable mirror of external registries.
The tagged commit and published package keep that value permanently. Availability
comes only from matching npm provenance, GitHub Release assets and signatures,
and MCP Registry readbacks.

Never change a published version from `candidate` to `released`, regenerate its
baseline, or publish different bytes under the same version. After publication,
the external readbacks are the release record and the frozen changelog entry
remains time-invariant. Any source, metadata, or documentation correction that
affects packaged bytes requires a new patch version and a new complete review.

1. Create the exact annotated version tag from that approved public commit.
2. Dispatch the release workflow from that tag with `publish` disabled.
3. Review the retained `release-candidate-<tag>` artifact. It contains the npm
   tarball, deterministic unsigned MCPB, Registry metadata, SBOM, and unsigned
   checksums produced from the same checkout.
4. Record the workflow run, tag commit, artifact digest, and review approval.

The workflow fails if its selected Git ref, input tag, package version, tag
object, commit, or artifact inventory differs. An ordinary branch dispatch is
not accepted as a release candidate.

## Stage 2: sign outside GitHub

1. Move the reviewed unsigned MCPB into the dedicated maintainer-controlled
   signing environment.
2. Sign that exact file with the Walter-approved identity. The certificate must
   chain to the root and intermediates pinned in the release commit; self-signed
   certificates are not accepted.
3. Verify the signed bundle locally with `scripts/verify-signed-mcpb.mjs` and
   calculate its SHA-256 digest. Confirm the embedded certificate fingerprint
   against the committed signing policy.
4. Remove temporary bundle copies and signing-session material according to the
   approved custody procedure. Never upload a private key, key backup, signing
   secret, or certificate-store export.

## Stage 3: draft-asset handoff

1. Manually create a **draft** GitHub Release for the exact existing annotated
   tag. Do not publish the draft.
2. Upload only the externally signed
   `n8n-mcp-community-<version>.mcpb` handoff asset.
3. Have Walter approve the signed asset SHA-256 out of band. Certificate identity
   comes only from the separately reviewed release commit.
4. Dispatch the workflow again from the same tag with `publish` enabled, the
   exact `PUBLISH <tag>` confirmation, and the approved signed-asset hash.

Before any publication, the protected job downloads the current unsigned
candidate and the draft asset, requires the repository-pinned policy to be
active, verifies the detached CMS signature and exact pinned certificate chain,
checks the approved asset hash, and proves that removing the canonical signature
block yields bytes identical to the reviewed unsigned MCPB. The verifier's
cryptographic self-test creates an ephemeral root/leaf chain and proves valid,
wrong-digest, wrong-identity, wrong-root, changed-payload, corrupted-signature,
wrong-purpose, non-fixed-certificate-path, and unconfigured-policy paths.

## Stage 4: controlled publication

After the protected environment approval, the workflow publishes the exact npm
tarball through trusted publishing, submits the pinned `server.json` to the MCP
Registry through GitHub OIDC, uploads the final checksums and remaining assets,
and converts the existing draft into the public GitHub Release. No job receives
an MCPB private key.

These services are not transactional. If a failure occurs after npm accepts the
immutable version, stop. Read back every completed external state and use a
separately reviewed continuation for only the missing service; do not retag,
overwrite, or blindly rerun the full publication job.

After all three channels agree, record the readbacks in the private release
ledger. Do not edit the tagged commit, the same-version package metadata, or the
approved baseline to mirror publication state.

[Back to the documentation map](README.md)
