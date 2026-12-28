# CLAUDE.md — go-template

go-template は、akira-toriyama の新しい Go の CLI の repo を作るためのテンプレート。中身は、`--help` と `--version` だけが
動く空の CLI で、そのまま build・test・CI が通る。

## 最初に読む

- task は furrow の board（private の [akira-toriyama/projects](https://github.com/akira-toriyama/projects)）にある。
  GitHub の issue は使わない。
- ここにあるものは、作った repo の全部に写る。1 つの道具だけが使うものは入れない。

## 仮の名前と説明

- 仮の名前は `go-template`。module の path、`cmd/<名前>`、repo の名前を同じにする。
- 説明の仮の文は `A command-line tool that does nothing yet`。`cmd/go-template/main.go`、`internal/cli/cli.go` の help の
  1 行目、`flake.nix` の 2 か所に、1 字も変えずに書く。新しい repo を作るときに、この文を丸ごと置き換えるため。test は、
  この文の一部も書かない。

## 配置（依存の向き: cmd → cli → version。version は repo の中の何も import しない）

- `cmd/go-template/main.go` — `os.Exit(cli.Execute())` だけ。
- `internal/cli` — 引数、stream、エラーの形、exit code の契約。exit code と `kind` は定数で、`go-template --help` が
  その定数から出す。
- `internal/version` — build の版（ldflags で注入し、無ければ VCS の stamp）。
- `flake.nix` — source からの `nix run`（版は `dev` と答える）と、道具の揃った `nix develop`。

層の契約の正本は、各 package の冒頭の doc comment。

## 規約

- 確認は `sh scripts/check.sh`。CI との違いは、その冒頭のコメントにある。binary の確認は `scripts/smoke.sh` に
  足す。`check.sh` と `build.yml` の両方がそれを呼ぶ。
- 依存は 0 を保つ。cobra も入れない。subcommand が要る道具は、repo を作った後に足す。
- テストは stdlib だけで書く（testify も `t.Parallel()` も使わない）。
- commit の規約は [CONTRIBUTING.md](https://github.com/akira-toriyama/.github/blob/main/CONTRIBUTING.md) と
  `glyph.toml`。push の前に `glyph lint --range origin/main..HEAD` をかける。
- hub の `.github` repo の fleet-sync が配るファイルは編集しない。次の実行で上書きされる。一覧は
  [fleet-sync.yml](https://github.com/akira-toriyama/.github/blob/main/.github/workflows/fleet-sync.yml) の `MANIFEST=` の
  行にあり、ほかに `.github/dependabot.yml` も配る。`build.yml` と `govulncheck.yml` はこの repo のもの。
