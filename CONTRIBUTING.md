# Contributing to alliecode

Thanks for your interest in alliecode! Contributions of all sizes are welcome.

## Before you start

- **Open an issue first** for anything bigger than a small fix, so we can agree on the approach before you put in the work.
- **Keep pull requests small and focused.** One change per PR is much easier to review.
- **Use [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages and PR titles, e.g. `fix: handle empty input` or `feat: add export command`.
- **Be kind.** This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security issues:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Development

You need Go (the version in `go.mod`) and, for the grep tool and its tests, [ripgrep](https://github.com/BurntSushi/ripgrep). Tasks are defined in `mise.toml`; [mise](https://mise.jdx.dev) installs the Go toolchain for you, but each task is a plain Go command you can run directly.

```sh
mise install              # optional: install the pinned Go toolchain
mise run build            # build ./bin/ac
mise run run              # go run ./cmd/ac
mise run test             # go test ./... -v
mise run test-unit        # unit tests only
mise run test-e2e         # deterministic e2e smoke tests
mise run lint             # golangci-lint run ./...
mise run fmt              # gofmt -s -w .
mise run check            # fmt + lint + test
```

CI (`.github/workflows/ci.yml`) runs `go build ./cmd/ac`, `go test ./...` and `go vet ./...`, plus a cross-build smoke test for Linux and Windows. Please make sure these pass locally before opening a PR.

Live-provider integration tests (`mise run test-live-providers*`, `test-integration-ollama`) need API keys or a local Ollama and are not run in CI.

## License

By contributing, you agree that your contributions will be licensed under the Apache License, Version 2.0, the same licence as the project (see [LICENSE](LICENSE)).
