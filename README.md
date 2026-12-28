# go-template

> The template for a new akira-toriyama repository that holds a command-line tool in Go.

It is a complete tool that does nothing yet: it prints its help and its version, and answers every other argument with an
error. It builds, passes its tests and runs in CI as it is, so a new repository starts from something that works.

The steps from this template to a new tool are not written yet.

## What the tool has

- **The contract is `go-template --help`**: the flags, the form of an error and the exit codes.
- **No dependency.** The tool uses only the standard library, so there is no `go.sum`, and `vendorHash` in `flake.nix`
  is `null`.
- **Its own name is a placeholder.** The module path, `cmd/go-template` and the repository have the same name, as in every
  tool made from it.

## Development

```sh
sh scripts/check.sh                   # build / vet / gofmt / test -race / lint / smoke
nix build                             # the same tool, built by flake.nix
nix develop                           # optional: go, golangci-lint, govulncheck, goreleaser
glyph lint --range origin/main..HEAD  # before pushing: the check CI runs
```

Commits follow the fleet
[commit convention](https://github.com/akira-toriyama/.github/blob/main/CONTRIBUTING.md);
this repository's `glyph.toml` is its machine-readable form.

## License

[MIT](LICENSE)
