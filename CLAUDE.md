# Redeye

## Releases

- Releases are cut with `make release-patch|minor|major` (see `scripts/release.sh`).
- When a release goes out, write release notes and add them to the GitHub release
  (`gh release edit vX.Y.Z --notes "..."` or `--notes-file`). Don't leave the body as
  only the auto-generated "Full Changelog" link.
- Notes should summarize user-facing changes since the previous tag
  (`git log vPREV..vX.Y.Z`), grouped briefly (e.g. New, Improved, Fixed), and keep the
  Full Changelog compare link at the bottom.
