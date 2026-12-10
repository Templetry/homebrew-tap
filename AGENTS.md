# AGENTS.md

Public Homebrew tap for the Templetry CLI (`templetry`) and MCP server (`templetry-mcp`) on macOS and Linux.

## Generated files
- `Formula/templetry.rb` is written by `bin/update.sh` from the latest `Templetry/engine` release. Do not hand-edit it.
- To change anything in the formula (desc, install, test), edit the heredoc template inside `bin/update.sh`, and keep both files in step.
- `.github/workflows/update.yml` runs the script daily (or on `engine-released`) and commits to `main`. Pull before editing.

## Check a change
- `bash -n bin/update.sh`
- `./bin/update.sh [tag]` needs network. It exits early if the formula already has that version, so template edits are not applied then.
- A missing hash does not stop the script (the failure inside the heredoc is ignored). Check that all 8 `sha256` values are 64 hex characters.
- With Homebrew, CI (`.github/workflows/test.yml`) runs `brew audit`, `brew install` and `brew test` on `Templetry/tap/templetry`, macOS and Linux.
- CI runs on pull requests, pushes to `main`, weekly and by hand. Without Homebrew, rely on the pull request run.

## Do not
- Do not type versions or hashes by hand, or compute hashes yourself: they come from the release's `SHA256SUMS`.
- Do not replace the symlink step in `test.yml` with `brew tap <path>`, or unpin `Homebrew/actions/setup-homebrew`.
- Do not commit or push unless asked. Use the configured git identity, with no `Co-Authored-By` or other trailers.
