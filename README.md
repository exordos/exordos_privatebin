<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Exordos PrivateBin

Exordos element wrapper for PrivateBin.

- Element name: `privatebin`
- Element version: `2.1.1`
- Upstream archive: `https://github.com/PrivateBin/PrivateBin/archive/refs/tags/2.1.1.tar.gz`

The pinned source and Elementizer build plan are recorded in
`exordos/elementizer.json`. The repository contains the Exordos wrapping;
the build fetches the upstream application source.

## Build locally

Run from the repository root with the Exordos CLI and a public SSH key:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

The generated artifacts go under `output/`. The `-f` option rebuilds existing
output.

## Versioning and releases

The Exordos CLI derives the element version from Git. The release tag for this
version is `2.1.1`. For a future release, tag the intended commit with the
corresponding element version and push it.

## GitHub Actions

`.github/workflows/exordos-element.yml` uses the shared Exordos CI workflow.
It runs on pushes to branches other than `master`, on tags, and by manual
dispatch. Tag builds are marked as `latest`. Configure the repository secret
`PUSH_CFG` for publishing.
