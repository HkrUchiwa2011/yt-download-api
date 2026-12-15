# Native advisory triage — 2026-12-15

The supplied image builds FFmpeg 9.1, Expat 2.11.0 and CPython 3.15.3 from
upstream source. The review uses affected ranges and the image build
configuration.

| Package | Advisory | Assessment |
|---|---|---|
| FFmpeg | CVE-2026-150003, CVE-2026-150646 | Both affect libswscale, which is disabled by build/build-ffmpeg.sh. |
| FFmpeg | CVE-2026-151018 through CVE-2026-151045 | The affected filters are not in the build's explicit filter allowlist. |
| CPython | CVE-2026-147483 | Backport CPython commit 04a2d78c194449a288525b58f071756d183ac625. http.client now rejects responses with conflicting Content-Length values. |
| Expat | Issue 1160 | The upstream list changed on December 11. Its remaining entries disclose no technical details. Keep the existing bounded parser process policy and track further changes by body hash. |

The FFmpeg build disables libswscale and enables only the filters listed in
build/build-ffmpeg.sh. The affected af_*, avf_*, and vf_* filters in this
advisory batch are absent from that allowlist. The review records these open
Debian tracker entries with the build-configuration reason.

The upstream Expat issue tracks undisclosed reports. Its public list does not
provide enough information to assess exploitability or identify additional
patches. A changed list requires a fresh review.
