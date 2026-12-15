# Changelog

## 0.1.0 (2026-12-15)


### ⚠ BREAKING CHANGES

* the server image moves from <platform registry>/images/tldr (patchy, KMS/keyless signed as this repository's release workflow) to ghcr.io/bitwise-media-group/tldr, signed keyless by the org's reusable release workflow (edge builds by this repository's release.yaml).
* the manifests artifact (manifests/tldr) and the terraform modules are no longer built from this repository; consume them from bitwise-media-group/technical-docs-app-manifests.

### Features

* **manifests:** ship tldr as an application image ([a9ec757](https://github.com/bitwise-media-group/tldr/commit/a9ec757ce235cd42fd85598c6ef5aa14c01b93de))
* **modules:** install tldr on GKE and EKS ([99f42df](https://github.com/bitwise-media-group/tldr/commit/99f42dffccfd95000ac79f48c460fda4312839c7))
* release tldr with goreleaser, a distroless image and a helm chart ([062f70f](https://github.com/bitwise-media-group/tldr/commit/062f70f4b5cbeadd9cec9a09c41992d9817ddf0c))
* **server:** serve, publish and prune documentation sites from a bucket ([3c15452](https://github.com/bitwise-media-group/tldr/commit/3c1545257b09cba80398b6f53bb73aeb3ffe4715))


### Bug Fixes

* **deps:** pin the cluster modules to tagged releases ([8e1c242](https://github.com/bitwise-media-group/tldr/commit/8e1c242ed818e3dae724b17826f5d568253b532e))
* **deps:** source the cluster modules from the Terraform registry ([2e2be02](https://github.com/bitwise-media-group/tldr/commit/2e2be02c45f92a00094aab08680d7efd09523d39))
* **deps:** upgrade Go to 1.27.5 and golang.org/x/net to v0.65.0 ([80781c6](https://github.com/bitwise-media-group/tldr/commit/80781c6c3c4d0654bb8118ff3bf11c49fe0cd43b))


### Code Refactoring

* move the cluster manifests and modules out of this repository ([5f3d7b9](https://github.com/bitwise-media-group/tldr/commit/5f3d7b992c46160890826d120b0eaad07bce4054))
