# [docker-images](https://github.com/nikarh/docker-images)

![GitHub](https://img.shields.io/github/license/nikarh/docker-images)
![GitHub Repo stars](https://img.shields.io/github/stars/nikarh/docker-images)

This repository contains a collection of Dockerfiles I use mostly for my home server.
All images are built and pushed to the docker hub on push to main and every Sunday without any caching to make sure that they always have the latest Alpine and dependencies.

Images target the following platforms:

- linux/amd64
- linux/arm64
- linux/arm/v7

## Images

- [nikarh/fileserver-imapsync](fileserver-imapsync/README.md)
- [nikarh/fileserver-libreddit](fileserver-libreddit/README.md)
- [nikarh/fileserver-rclone](fileserver-rclone/README.md)
- [nikarh/fileserver-samba](fileserver-samba/README.md)
- [nikarh/mediafire-bulk-downloader](mediafire-bulk-downloader/README.md)
- [nikarh/a9-cam-reverse](a9-cam-reverse/README.md)
- [nikarh/beets-flask](beets-flask/README.md)
- [nikarh/ha_bambu_lab_p1_spaghetti_detection_standalone](ha_bambu_lab_p1_spaghetti_detection_standalone/README.md)
- [nikarh/bazarr-plus](bazarr-plus/README.md)

## Verifying

Each image on Docker Hub has signed GitHub attestations of where it was built (provenance) and of what it contains (an
SPDX SBOM for each platform):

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
