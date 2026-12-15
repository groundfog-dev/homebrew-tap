# groundfog Homebrew tap

[![Test](https://github.com/groundfog-dev/homebrew-tap/actions/workflows/test.yml/badge.svg)](https://github.com/groundfog-dev/homebrew-tap/actions/workflows/test.yml)

[Homebrew](https://brew.sh) formula for [groundfog](https://groundfog.dev), which emulates Google Cloud locally and in CI. It works on macOS and Linux, on Intel and ARM.

```sh
brew install groundfog-dev/tap/groundfog
groundfog version
```

`brew upgrade groundfog` moves to the latest release. The formula installs the signed release binary from [groundfog-dev/groundfog](https://github.com/groundfog-dev/groundfog/releases), checked against the release's `SHA256SUMS`. To check its signature and provenance as well, see [Verify a release](https://groundfog.dev/get-started/verify-a-release/).

## How it stays current

The release workflow in groundfog-dev/groundfog generates `Formula/groundfog.rb` from each release's `SHA256SUMS` and commits it here, using a GitHub App that can write only to this repository. Don't edit the formula by hand: the next release overwrites it. Change the generator instead: `internal/devtool/homebrew.go`.

## Problems

Report problems with groundfog itself on [groundfog-dev/groundfog](https://github.com/groundfog-dev/groundfog/issues). Open an issue here only for problems with the formula.
