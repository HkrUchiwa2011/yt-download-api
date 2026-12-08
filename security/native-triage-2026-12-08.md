# Native advisory triage — 2026-12-08

The supplied image builds FFmpeg 9.1 and Expat 2.11.0 from upstream source.
The review uses the affected ranges and the image's build configuration.
[Debian security tracker](https://security-tracker.debian.org/tracker/)

| Package | Advisory | Assessment |
|---|---|---|
| FFmpeg | CVE-2025-71475, CVE-2025-71476 | The affected AAC and HEVC decoder ranges end before 9.1. |
| FFmpeg | CVE-2026-137905, CVE-2026-137906 | The IMF demuxer is disabled. |
| FFmpeg | CVE-2026-137907 | The boxblur filter is disabled. |
| FFmpeg | CVE-2026-137908 through CVE-2026-137911 | The affected SVT-AV1, XSUB, PCX and XWD encoders are disabled. |
| FFmpeg | CVE-2026-144455 | The image disables libswscale, which includes the affected LoongArch converter. |
| FFmpeg | CVE-2026-144456 | The DASH demuxer is disabled. |
| FFmpeg | CVE-2026-145314 | The MPEG-1 and MPEG-2 video decoders are disabled. |
| Expat | CVE-2026-137951 | The build uses narrow characters. The affected mode requires `XML_UNICODE`. |
| Expat | CVE-2026-137992 | Backport the upstream fix for duplicate attribute declarations. |
| Expat | CVE-2026-139881 | Backport the upstream fix for short reads from the fallback entropy device. |
| Expat | CVE-2026-141595 | Backport the upstream fix for per-element scans of valueless attribute declarations. |
| Expat | CVE-2026-141596 | The affected path requires resumable parser suspension. CPython's only `XML_StopParser` call aborts parsing with `XML_FALSE`. |

The upstream list now records the fixes for CVE-2026-139881, CVE-2026-141595
and CVE-2026-141596. The first two are backported above. The last requires
resumable parser suspension. Upstream classified the other resolved entries
as correctness or hardening changes. The December 4 report awaits upstream
validation and public details. The watch now tracks changes from this review.
[Expat pending security issues](https://github.com/libexpat/libexpat/issues/1160)
