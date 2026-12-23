# som-language/.github

What the som packages share. `.github/workflows/package.yaml` is their CI: each
package's own workflow only calls it, so a change here applies to all of them at their next run.
`setup` installs som and C libraries, for any workflow: `uses: som-language/.github/setup@main`.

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
    secrets: inherit
    # with:
    #   gpu: true # its tests need one
```

What its `@package.som` says has to be installed is (`som package system`), its packages' too.

And this, as `.gitattributes`, for GitHub to highlight its som, as Rust, without counting it as Rust:

```
*.som linguist-language=Rust linguist-detectable=false
```

To be found by `package("name", "0.1")`, it's added to [the registry](https://github.com/som-language/registry), once,
which makes a version of each commit on `main` that passes. The CI tells it, with the organization's secret
`REGISTRY_TOKEN`: a fine-grained token for `som-language/registry` alone, with "Actions: read and write".
