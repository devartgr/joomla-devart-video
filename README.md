# DevArt Video

DevArt Video is a Joomla 6 video platform package for managing, synchronizing,
and presenting YouTube and local videos.

## Requirements

- Joomla 6+
- PHP 8.3+

## Package

[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)

Version `1.2.5` contains:

- `com_devartvideo`
- `mod_devartvideo`
- `plg_task_devartvideo`
- `plg_content_devartvideocomments` (thin DevArt Comments host)
- `plg_content_devartvideorating` (thin DevArt Rating host)

## Download

- Package: [`pkg_devartvideo_v1.2.5.zip`](https://github.com/devartgr/devart-video/releases/download/v1.2.5/pkg_devartvideo_v1.2.5.zip)
- SHA-256: `e6d800df73e27099958fabce97149c1219e719c945b1beeed1c64e88cdc07e31`
- Release: https://github.com/devartgr/devart-video/releases/tag/v1.2.5

The component provides the administrator dashboard, videos, categories, tags,
sources, advertising, sync history, tools, settings, and embed management, plus
the frontend video views and players. The site module displays curated video
lists or a player. The task plugin runs scheduled source synchronization. The
Comments content plugin optionally mounts the DevArt Comments panel on video
detail when `com_devartcomments` is installed and Comments Settings
`enable_video` is On. The Rating content plugin optionally mounts DevArt Rating
stars when `com_devartrating` is installed and Rating Settings `enable_video`
is On.

## Development

`source/` is the only development source. Generated packages belong under
`builds/`.

Validate and build with:

```shell
php scripts/validate.php
php scripts/build.php
```

The build script follows `source/package/pkg_*.xml`, creates only the inner ZIPs
declared by that manifest, and writes an outer package plus its SHA-256 file.

## Verification

Repository validation and package generation do not constitute Joomla runtime
verification. Complete `qa/checklist.md` in a real Joomla installation before
recording the baseline as verified.

> DevArt is not affiliated with or endorsed by the Joomla! Project or Open Source Matters, Inc.
> Joomla! is a registered trademark of Open Source Matters, Inc.
