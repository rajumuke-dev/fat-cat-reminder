# 🐱 Fat Cat Reminder

[![License: MIT](https://img.shields.io/github/license/rajumuke-dev/fat-cat-reminder)](LICENSE) [![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)](#) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md) [![Stars](https://img.shields.io/github/stars/rajumuke-dev/fat-cat-reminder?style=social)](https://github.com/rajumuke-dev/fat-cat-reminder)
[![Forks](https://img.shields.io/github/forks/rajumuke-dev/fat-cat-reminder)](https://github.com/rajumuke-dev/fat-cat-reminder/network/members)
[![Issues](https://img.shields.io/github/issues/rajumuke-dev/fat-cat-reminder)](https://github.com/rajumuke-dev/fat-cat-reminder/issues)

macOS menu-bar app: after a work interval it covers the screen with a transparent-background video of a fat cat that walks around, lies down, and reminds you to rest or drink water.

<div align="center">

![Demo](docs/demo.gif)

<sub>Illustrative animation built from the app's real cat frames (not a screen recording). Cat video: FASTILY, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (Wikimedia Commons); frames in `docs/demo.gif` are shared under the same license.</sub>

</div>

## Build
```
./build.sh        # builds and installs ~/Applications/FatCatReminder.app
```

## Cat clips (not included)
The app expects three transparent HEVC clips in `Resources/`: `cat-walk.mov` (loop), `cat-settle.mov` (plays once), `cat-sit.mov` (loop).
Make them from a video you have the rights to:
```
FULL_FRAME=1 tools/make-cat-video.sh <video> walk|sit [start_sec] [duration_sec]
```
Without clips the app still runs but shows no cat.

## Config (env vars)
`REST_WORK` (25 min), `REST_WATER` (40 min), `REST_BREAK` (5 min), `REST_WATER_BREAK` (30 s), `REST_IDLE` (3 min).
Flags: `--rest-now`, `--water-now`.

## Contributing and security
Fork, branch, and open a Pull Request; see [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities privately per [SECURITY.md](SECURITY.md). Licensed under [MIT](LICENSE).

## ⭐ Star History

<a href="https://star-history.com/#rajumuke-dev/fat-cat-reminder&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=rajumuke-dev/fat-cat-reminder&type=Date&theme=dark" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=rajumuke-dev/fat-cat-reminder&type=Date" />
  </picture>
</a>

If you find this project useful, please ⭐ star the repo, it helps others discover it.
