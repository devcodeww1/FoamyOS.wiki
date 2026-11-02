## Releases

FoamyOS releases are published on [GitHub](https://github.com/devcodeww1/FoamyOS/releases).

### Current releases

| Version | Date | Notes |
|---|---|---|
| **0.2** | Oct 31, 2025 | First public update |

### How releases work

1. A new version tag is pushed to the repository
2. GitHub Actions automatically builds the OS image
3. The image is uploaded as a release asset
4. (Optionally) the image is signed with cosign

### Downloading a release

1. Go to [github.com/devcodeww1/FoamyOS/releases](https://github.com/devcodeww1/FoamyOS/releases)
2. Pick the latest version
3. Download the image (`.qcow2` or `.iso`)
4. Boot it in a VM or write it to a USB drive

### Changelog format

Each release should include:
   