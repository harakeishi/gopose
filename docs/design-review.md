# Design review with digo

The initial [Design IR](../design/port-detection.yaml) covers system port detection. It links the `netstat` parser to the port conflict requirement, supported output formats, and checks for duplicate ports and CLI output. The entries are proposed for maintainer review. Keep [DESIGN.md](../DESIGN.md), the code, and the tests as the sources of evidence.

## Try the review locally

With Go 1.22 or newer, install the two digo binaries at the revision used for this setup. Run the review commands from the gopose repository root on Unix.

```bash
go install github.com/harakeishi/digo/cmd/digo@4ccb5d16afb3c66fcb66f014626191ffd929f6c6
go install github.com/harakeishi/digo/cmd/digo-review@4ccb5d16afb3c66fcb66f014626191ffd929f6c6

scratch=$(mktemp -d)
digo validate -f design --check-evidence --root .
digo export -f design > "$scratch/ir.json"
digo-review --ir "$scratch/ir.json" \
  --changed-code internal/scanner/netstat.go --code-root . --format markdown
```

The example treats the parser as a changed file. For a PR, pass the actual changes instead. Set `BASE` to the revision the PR is being reviewed against, and run these commands from the PR checkout in the same shell. Export the IR from the base checkout instead if you want to review a change against the previously recorded design.

```bash
git diff --name-only --no-renames -z "$BASE" HEAD -- > "$scratch/paths"
digo-review --ir "$scratch/ir.json" \
  --changed-list "$scratch/paths" --root . --code-root . --format markdown
```

Read the linked requirements and tests alongside the code diff. The report lists candidates based on recorded links. Run the relevant tests to verify behavior.

When a source changes, review every item that cites it before refreshing its hash. Keep IDs for the same design concepts, update the affected quotes and locations, and run validation again. AI can draft those changes. Maintainers decide whether to approve new or changed design claims.
