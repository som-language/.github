# som-language/.github

What the som packages share. `.github/workflows/package.yaml` is their CI and releases: each
package's own workflow only calls it, so a change here applies to all of them at their next run.

A new package needs this, as `.github/workflows/ci.yaml`:

```yaml
name: ci
on:
  push:
    branches: [main, dev]
  pull_request:
jobs:
  package:
    uses: som-language/.github/.github/workflows/package.yaml@main
    permissions:
      contents: write
    # C libraries it needs installed, if any, as Homebrew calls them:
    # with:
    #   brew: sdl3
    #   gpu: true # its tests need one
```

And this, as `.gitattributes`, for GitHub to highlight its som, as Rust, without counting it as Rust:

```
*.som linguist-language=Rust linguist-detectable=false
```
