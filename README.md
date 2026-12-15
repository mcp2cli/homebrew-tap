# mcp2cli Homebrew tap

```sh
brew install mcp2cli/tap/mcp2cli
```

The formula installs the signed release binaries from
[mcp2cli/source-code releases](https://github.com/mcp2cli/source-code/releases):
native builds on macOS (Apple silicon and Intel), static musl builds on Linux
(x86_64 and arm64).

`Formula/mcp2cli.rb` is generated. Each stable release of mcp2cli writes it
(`release.yml`, job `homebrew`) from `tools/homebrew/mcp2cli.rb.in` in
mcp2cli/source-code. Change the template there, not here.

Other install methods: <https://mcp2cli.dev>.
