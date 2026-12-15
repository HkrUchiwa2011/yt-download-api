# Native components in the supplied Docker image

The Python application can also run outside Docker. These choices apply to the
image shipped by this repository; other deployments manage their own native
packages.

The build uses separate compiler stages. Compilers, fixture-generation FFmpeg
and test binaries are absent from the final runtime. Source downloads require
the SHA-256 digests pinned in `Dockerfile`.

## FFmpeg 9.1-yt1

The official 9.1 release archive was verified with the release signature and
the signing key published at https://ffmpeg.org/ffmpeg-devel.asc. Fingerprint:
`FCF986EA15E6E293A5644F10B4322F04D67658D8`.

`build-ffmpeg.sh` enables local MP4/WebM/MPEG-TS and audio processing, video
stream copying and MP3 encoding. yt-dlp downloads streams; FFmpeg has only
`file` and `pipe` protocols. XML, DASH/HLS manifest demuxers, SFTP/RTSP,
devices, graphical libraries, hardware accelerators and unused codecs are
omitted. MPEG-TS input permits processing segments downloaded by yt-dlp's
native HLS downloader. FLAC decoding, parsing and demuxing are excluded: they
are unnecessary for YouTube streams and expose CVE-2026-125221's recursive
parser. This is not a general-purpose FFmpeg installation.

FFmpeg 9.1 incorporates the previous encryption-list, HDR, AAC, AV1,
Vorbis and VP9 backports. The upstream MOV demuxer now appends encryption
side data with amortized growth. The sole local patch keeps the existing
limit of 64 PSSH records per MOV input to bound DRM metadata processing.

Patches apply with zero fuzz; a changed upstream layout fails the build instead
of silently omitting fixes. `test-native.c` checks a 100,000-node list on a
128 KiB stack and HDR metadata round trips without tone mapping. Media tests
exercise actual conversions, stream merging and rejection of excessive PSSH
metadata. The native harness also rejects oversized AAC packets, bounds AV1
OBUs in one packet and across packets, checks cleanup after rejected AV1 input,
counts a single parse of corrupt Vorbis extradata, and confirms FLAC is absent.
Media fixtures cover VP9/Opus and AV1/AAC stream merging and Vorbis-to-MP3
conversion. Local execution is on amd64; the 32-bit VP9 arithmetic fix is
present in upstream 9.1 and has not been executed on a 32-bit target.

FFmpeg libraries are shared and include development headers. LGPL license
files, source URL/digest, applied patches and configuration are installed in
`/opt/ffmpeg/share`, including `config_components.h` for the compiled component
inventory. Debian's shared libmp3lame is used for MP3 encoding.
Application code remains MIT; these components retain their own licenses.
When distributing binaries, provide corresponding sources and patches as
required by those licenses.

## Expat 2.11.0 and CPython 3.15.3

CPython bundles Expat 2.11.0. That Expat release fixes CVE-2026-124317,
CVE-2026-128241 and CVE-2026-134703. The build uses a shared copy with the
additional fixes below. [Expat release notes](https://github.com/libexpat/libexpat/releases/tag/R_2_11_0)

`build-pyexpat.sh` rebuilds the matching CPython extension against a shared
Expat 2.11.0 library. `_elementtree` uses that same parser via the C API.
The build verifies the base Python version, source digests, loaded parser
version, shared-library path and an ElementTree parse. Sources and licenses are recorded in
`/opt/expat/share`. Changing the Python base version requires updating the
matching source version/digest and extension destination together.

The build applies the upstream Expat fixes for duplicate attribute declarations,
per-element attribute processing and short reads from the entropy device.
The library patches are shipped in `/opt/expat/share/expat-patches`.
[CVE-2026-137992](https://github.com/libexpat/libexpat/commit/ae1ada35c87169f48202ac37b007c27c92cc5a61)
[CVE-2026-139881](https://github.com/libexpat/libexpat/commit/506dc1424afcfea4837f3b402aa9de0ce44e08b4)
[CVE-2026-141595](https://github.com/libexpat/libexpat/commit/d6febd894fd9e1df62af203d16bd478f7e7e50b4)

CPython 3.15.3 includes the cookie policy fix for CVE-2026-124249 and the
HTTP framing fixes for CVE-2026-103995. The Docker tests cover the cookie
policy and valid HTTP framing whitespace.
The build also backports CPython commit
`04a2d78c194449a288525b58f071756d183ac625` for CVE-2026-147483. The Docker
tests verify that conflicting `Content-Length` values are rejected while
matching repeated values remain valid.

The build also applies upstream hostname verification for
`ssl.get_server_certificate()` when a custom CA bundle is provided. The
patched `ssl.py` ships in the runtime and the patch is recorded in
`/opt/expat/share/python-patches`. [CVE-2026-19552 fix](https://github.com/python/cpython/commit/8dde46eaa6baf5f027a7234845b20d50b509624e)

Source-built components must be reviewed separately from Debian package scan
results. A scanner failing to inventory a binary does not establish that it
has no vulnerabilities. Upstream Expat also tracks undisclosed issues at
https://github.com/libexpat/libexpat/issues/1160; the latest release does not
guarantee absence of unknown or pending flaws. Metadata and jobs run in
bounded child processes; Docker limits remain relevant.

## Local verification

Start an isolated Redis bound to localhost, as described in the main README,
then run:

```bash
docker build --target tests -t yt-download-api:tests .
docker run --rm --network host \
  -e TEST_REDIS_URL=redis://127.0.0.1:16379/15 yt-download-api:tests
docker build -t yt-download-api:local .
```

The test image uses `/usr/bin/ffmpeg` only to create fixtures; transfers,
conversion, merging and probes use production `/opt/ffmpeg/bin` executables.
The `tests` stage is separate from the default final `runtime` stage.
