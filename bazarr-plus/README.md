# nikarh/bazarr-plus

[Bazarr+](https://github.com/LavX/bazarr) (a Bazarr fork: subtitles for Sonarr/Radarr) built
from a pinned upstream commit. The build follows upstream's Dockerfile. The image is the same as
upstream's apart from where the source comes from (fetched by commit, with the frontend built in a
stage of its own), and it is amd64 only.

Pinned: [`v2.8.2`](https://github.com/LavX/bazarr/releases/tag/v2.8.2)
([`f753c3e`](https://github.com/LavX/bazarr/commit/f753c3e3a77dabed373392ac5489067a0422ec20),
2026-12-17), which includes:

- starting as a non-root user (`user: 1000:1000`) works: the entrypoint checks `/config` and execs
  tini and the supervisor directly ([#876](https://github.com/LavX/bazarr/pull/876))
- x86-64 CPUs without SSE4.2/POPCNT start instead of crashing in numpy
  ([#877](https://github.com/LavX/bazarr/pull/877))

CPU: x86-64-v2 (SSE4.2 and POPCNT); nothing needs AVX. numpy 2.5 and the sync engines that use
it (ffsubsync, autosubsync) need x86-64-v2; on an older CPU Bazarr+ starts and offers only ALASS.
Checked on an emulated Goldmont CPU (QEMU `Denverton`, the class of Celeron/Pentium Silver
J4xxx/J5xxx: no AVX): the app starts and serves its UI, and numpy, every installed Python module,
the provider environments, ffmpeg, mediainfo, ALASS, ffsubsync and autosubsync run.

Works with `read_only: true` and `cap_drop: [ALL]` when started as 1000:1000. Writable paths:

| path | what |
|---|---|
| `/config` | config, database, logs, plugins (volume), owned by 1000 |
| `/tmp` | the supervisor's port file (read by the healthcheck), temp files (tmpfs) |

Build args: `BAZARR_REF` (full commit), `BAZARR_VERSION` (shown in System Status), `BUILD_DATE`.
To move to a newer commit, diff upstream's `Dockerfile` between the two commits and carry the
changes over.

## License

Bazarr+ is licensed under the [GNU General Public License v3.0](https://github.com/LavX/bazarr/blob/development/LICENSE);
its source is at the commit above.
