# Agent notes

- Open PRs against `shorebird` (the default branch). `main` mirrors upstream goccy and keeps its unpinned workflow actions, which the org's SHA-pinning policy fails at Set up job.
- This is shorebirdtech's fork of goccy/bigquery-emulator, and `gh` may default to upstream goccy: pass `--repo shorebirdtech/bigquery-emulator` or a full PR URL to every `gh pr`/`gh issue` command.
- Run `make test/e2e` with `TZ=UTC`: googlesqlite builds DATE values in local time, so off-UTC hosts get dates off by one. We only run the emulator in UTC containers, so it isn't fixed (a fix needs a googlesqlite fork).
