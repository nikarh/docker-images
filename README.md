# [docker-images](https://github.com/nikarh/docker-images)

![GitHub](https://img.shields.io/github/license/nikarh/docker-images)
![GitHub Repo stars](https://img.shields.io/github/stars/nikarh/docker-images)

This repository contains a collection of Dockerfiles I use mostly for my home server.
All images are built and pushed to Docker Hub on every push to main and every Sunday, without any caching, so they always pick up the latest version of their base image (Alpine, Debian-based Python, rclone or an upstream image) and of their dependencies.
Pull requests build them without pushing.

Each image is built in a job with no credentials, as an OCI archive with its SBOM and provenance. A job holding only
the Docker Hub credentials pushes that archive as it is (the digest is checked) and updates the image's description on
Docker Hub from its README; a job holding only GitHub's OIDC token signs the attestations
([`.github/workflows/image.yml`](.github/workflows/image.yml)). The workflows use GitHub's own actions and
`jdx/mise-action` only, pinned to commits (`.github/allowed-actions.txt`, checked by `scripts/check-actions.sh`);
`mise run ci` runs that check and actionlint.

Images are built for linux/amd64, linux/arm64 and linux/arm/v7 unless their directory has a `.platforms` file that
lists fewer. Each image below lists the platforms it is built for.

## Images

- [nikarh/a9-cam-reverse](a9-cam-reverse/README.md): linux/amd64, linux/arm64, linux/arm/v7
- [nikarh/bazarr-plus](bazarr-plus/README.md): linux/amd64
- [nikarh/beets](beets/README.md): linux/amd64
- [nikarh/beets-flask](beets-flask/README.md): linux/amd64
- [nikarh/fileserver-imapsync](fileserver-imapsync/README.md): linux/amd64, linux/arm64, linux/arm/v7
- [nikarh/fileserver-rclone](fileserver-rclone/README.md): linux/amd64, linux/arm64, linux/arm/v7
- [nikarh/fileserver-samba](fileserver-samba/README.md): linux/amd64, linux/arm64, linux/arm/v7
- [nikarh/ha_bambu_lab_p1_spaghetti_detection_standalone](ha_bambu_lab_p1_spaghetti_detection_standalone/README.md): linux/amd64
- [nikarh/mediafire-bulk-downloader](mediafire-bulk-downloader/README.md): linux/amd64, linux/arm64, linux/arm/v7

## Verifying

Each image on Docker Hub has signed GitHub attestations of where it was built (provenance) and of what it contains (an
SPDX SBOM for each platform), stored on GitHub and found by the image's digest:

```sh
gh attestation verify oci://docker.io/nikarh/<image>:latest --repo nikarh/docker-images
# The signed SBOMs:
gh attestation verify oci://docker.io/nikarh/<image>:latest --repo nikarh/docker-images \
  --predicate-type https://spdx.dev/Document/v2.3 --format json --jq '.[].verificationResult.statement.predicate'
```

The images also carry BuildKit's SBOM and provenance attestations:

```sh
docker buildx imagetools inspect nikarh/<image>:latest --format '{{json .SBOM}}'
docker buildx imagetools inspect nikarh/<image>:latest --format '{{json .Provenance}}'
```

## License

This project is licensed under the [MIT License](LICENSE), except for the `ha_bambu_lab_p1_spaghetti_detection_standalone` component, which is licensed under the [GNU General Public License v3.0](ha_bambu_lab_p1_spaghetti_detection_standalone/LICENSE), and the software the `bazarr-plus` image builds ([Bazarr+](https://github.com/LavX/bazarr), GPLv3).
