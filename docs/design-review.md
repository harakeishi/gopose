# Design review with digo

The initial [Design IR](../design/port-detection.yaml) covers system port detection, conflict identification, and the CLI conflict table. It records the netstat formats and parser behavior that reviewers should check. The entries are proposed for maintainer review.

The parser and conflict detector have separate component records because they own different requirements and the detector uses the system port list. A requirement may link directly to an implementation reference when a single implementation owns that behavior, as with the CLI conflict table. The command that passes detection results to the presenter is outside the initial corpus. For detection changes that could affect what users see, also review the CLI output and its end-to-end test.

## Try the review locally

Use an authenticated GitHub CLI account with read access to the digo repository, Go 1.22 or newer, and a Unix environment. From the gopose checkout, build the binaries from the pinned digo revision. Contributors without digo access can skip the digo commands. A maintainer can run the checks during PR review.

```bash
scratch=$(mktemp -d)
gh repo clone harakeishi/digo "$scratch/digo"
git -C "$scratch/digo" checkout --detach 4ccb5d16afb3c66fcb66f014626191ffd929f6c6
(
  cd "$scratch/digo" &&
    go build -o "$scratch/digo-cli" ./cmd/digo &&
    go build -o "$scratch/digo-review" ./cmd/digo-review
)
```

Run the following from the gopose repository root in the same shell. The example treats the parser as a changed file.

```bash
"$scratch/digo-cli" validate -f design --check-evidence --root .
"$scratch/digo-cli" export -f design > "$scratch/ir.json"
"$scratch/digo-review" --ir "$scratch/ir.json" \
  --changed-code internal/scanner/netstat.go --code-root . --format markdown
```

For a PR, start with the install block, then set `BASE` to its target branch or revision (for example, `origin/main`) and run from the PR checkout. The three-dot diff lists changes from the common ancestor to the PR tip. To review against a previous design, point the export command at `design/` in a checkout of that revision, if it contains a corpus.

```bash
"$scratch/digo-cli" export -f design > "$scratch/ir.json"
git diff --name-only --no-renames -z "$BASE"...HEAD -- > "$scratch/paths"
"$scratch/digo-review" --ir "$scratch/ir.json" \
  --changed-list "$scratch/paths" --root . --code-root . --format markdown
```

A change to any tracked evidence file can trigger a stale-hash error during validation. Use the review report to find what cites that file before refreshing its fingerprint, even if the original quote still matches. Keep existing IDs for the same design concepts, update the affected quotes and locations, and validate again. Use the actual test results to verify behavior. AI can draft changes.

When finished, delete the temporary checkout and reports in the directory printed by `printf "%s\n" "$scratch"`.

## Approve design claims

Keep new or substantively changed entries at `status: proposed` until a maintainer explicitly approves the specific item or relationship in PR review. Before approving, check that the source supports the claim, the implementation reference points to the intended responsibility, and any behavior relied on is covered by relevant tests or other verification. Once approved, set `status: accepted`. Keep `basis: inferred` when the relationship was inferred. Acceptance records a design decision. Implementation and test results are verified separately.
