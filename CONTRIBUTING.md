# Contributing to forklift

Thanks for helping. Bug fixes, docs and bug reports are all welcome.

forklift is a small tool and should stay one. Before you build a new feature, please open an
issue, so we can agree that it fits before you spend time on it.

## Development setup

You need Go, the version in `go.mod` or newer.

```sh
git clone https://github.com/fabelhaft-io/forklift.git
cd forklift
go build ./...
go test ./...
go run ./cmd/forklift version
```

To try forklift on your own forks, use `go run ./cmd/forklift sync -dry-run`: it lists what
would be synced and changes nothing. A real sync can't be undone by forklift.

Before you open a pull request, run:

```sh
go vet ./...
go test -race ./...    # -race needs cgo; on Windows without a C compiler, use go test ./...
```

CI also runs [golangci-lint](https://golangci-lint.run) on every pull request.
[CLAUDE.md](CLAUDE.md#commands) has the command to run the same version locally.

## Conventions

[CLAUDE.md](CLAUDE.md) describes the design and the code conventions. It is written for
Claude Code, but it applies to everyone, whether or not you use an AI assistant. If you do,
you are still responsible for understanding and testing what you submit.

Tests must never call the real GitHub API. Keep tokens, emails, names and any other personal
data out of test fixtures.

## Pull requests

- Keep each pull request focused on one change, and explain *why* in the description.
- Add or update tests for behavior changes.
- Update `README.md` when user-facing behavior changes, and `CLAUDE.md` when the design does.

## Security

Please don't report security issues in public issues. See [SECURITY.md](SECURITY.md).

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By taking part, you
agree to uphold it.

## License

By contributing, you agree that your contributions are licensed under the
[Apache License 2.0](LICENSE), the same license as the project.
