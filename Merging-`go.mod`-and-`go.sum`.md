1. Manually merge `go.mod`.
   * If the same module appears twice, keep the entry with the higher version.
2. Clobber `go.sum` with `git checkout --theirs go.sum` (or `--ours`).
3. Fix up both files with `go mod tidy`.