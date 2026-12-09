# ffmpeg

[FFmpeg](https://ffmpeg.org/) — record, convert and stream audio and video. A single self-contained binary, built natively for Linux, macOS, and Windows.

[![CI](https://github.com/unpins/ffmpeg/actions/workflows/ffmpeg.yml/badge.svg)](https://github.com/unpins/ffmpeg/actions)
![Linux](https://img.shields.io/badge/Linux-✓-success?logo=linux&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-✓-success?logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-✓-success?logo=windows&logoColor=white)

Part of the [unpins](https://unpins.org) catalog; install it with [`unpin`](https://github.com/unpins/unpin): `unpin install ffmpeg`.

Ships `ffmpeg` and `ffprobe`. The `ffplay` player is not included.

## Usage

Run the `ffmpeg` program with [unpin](https://github.com/unpins/unpin):

```bash
unpin ffmpeg -i input.mp4 -c:v libx264 -c:a aac output.mkv
```

To install the programs onto your PATH:

```bash
unpin install ffmpeg
```

`unpin install ffmpeg` creates the `ffmpeg` and `ffprobe` commands.

| command   | what it does                                        |
| --------- | --------------------------------------------------- |
| `ffmpeg`  | transcode and process audio / video                 |
| `ffprobe` | inspect a media file's streams, format and metadata |

## Man pages

13 man pages are embedded in the binary: the two programs and FFmpeg's
reference manuals. Read them with `unpin man ffmpeg` (the `ffmpeg` page),
`unpin man ffmpeg ffprobe`, or `unpin man ffmpeg ffmpeg-filters` — likewise
`ffmpeg-codecs`, `ffmpeg-formats`, `ffmpeg-protocols`, `ffmpeg-devices`,
`ffmpeg-bitstream-filters`, `ffmpeg-utils`, `ffmpeg-scaler`,
`ffmpeg-resampler`, and the complete `ffmpeg-all` and `ffprobe-all`.

## Build locally

```bash
nix build github:unpins/ffmpeg
./result/bin/ffmpeg -version
```

Or run directly:

```bash
nix run github:unpins/ffmpeg -- -version
```

The first invocation will offer to add the [unpins.cachix.org](https://unpins.cachix.org) substituter so most pulls come pre-built.

## Manual download

The [Releases](https://github.com/unpins/ffmpeg/releases) page has standalone binaries for manual download.

## Features

`ffmpeg -buildconf` lists what this build was configured with. Beyond FFmpeg's
built-in codecs, formats and filters:

### On Linux, macOS and Windows

- **Network** — HTTPS and the other TLS protocols (OpenSSL), SRT (libsrt), SFTP
  (libssh), RIST (librist), and RTMP including `rtmps://`, `rtmpe://` and
  `rtmpts://`
- **Video encoders** — libx264 and libopenh264 (H.264), libx265 and libkvazaar (H.265; x265 in 8/10/12-bit, 8-bit only on 32-bit Linux), libsvtav1, libaom and librav1e (AV1), libvpx (VP8/VP9), libvvenc (H.266/VVC), liboapv (APV), libxeve (MPEG-5 EVC; not on Linux ARM, POWER or RISC-V), libxavs and libxavs2 (AVS/AVS2), libxvid, libtheora
- **Video decoders** — libdav1d (AV1), libxevd (MPEG-5 EVC; not on Linux ARM, POWER or RISC-V), libdavs2 (AVS2), libuavs3d (AVS3), liblcevc-dec (LCEVC; not on POWER or RISC-V)
- **Audio encoders** — libopus, libvorbis, libmp3lame and libshine (MP3), libtwolame (MP2), libspeex, libopencore-amrnb, libvo-amrwbenc (AMR-WB), libgsm, libilbc, libcodec2, liblc3
- **Audio decoders** — libopencore-amrwb, libopenmpt and libmodplug (tracker formats: MOD / XM / IT / S3M / MPTM / …), libgme (NES / SNES / Genesis / Game Boy / MSX chiptunes)
- **Audio processing** — libsoxr (resampler), librubberband (time-stretch / pitch-shift), libbs2b (stereo crossfeed), libmysofa (HRTF / `sofalizer`)
- **Speech** — whisper (`whisper` filter, speech to text; needs a whisper.cpp model file), flite (`flite` source, text to speech)
- **Images** — libwebp, libjxl (JPEG XL), libopenjpeg (JPEG 2000), librsvg (SVG), zimg (`zscale`), lcms2 (ICC profiles), OpenColorIO (`ocio`; needs an OCIO config), cairo (`drawvg`)
- **Compression** — zlib, bzip2, lzma, iconv, snappy (HAP)
- **Text and subtitles** — libass, freetype, harfbuzz, fribidi, fontconfig (`subtitles`, `drawtext`), libaribb24 and libaribcaption (ARIB subtitles)
- **Streaming manifests** — libxml2 (DASH / HLS)
- **DVD and Blu-ray** — libdvdread and libdvdnav (`dvdvideo`), libbluray. Unprotected discs only: libdvdcss, which decrypts commercial DVDs, is not included
- **Filters** — libqrencode (QR codes), libquirc (QR decoding), libvidstab (stabilization), libvmaf (quality metric), libzmq (`zmq` / `azmq`, commands at run time)
- **Teletext** — libzvbi (DVB teletext and VBI)
- **Fingerprints** — the chromaprint muxer (AcoustID)

### Linux only

These rely on Linux kernel interfaces:

- **kmsgrab** — KMS / DRM screen capture via libdrm (needs `CAP_SYS_ADMIN` or DRM master)
- **x11grab** — X11 screen capture via libxcb
- **CD audio** — libcdio + libcdio-paranoia
- **Terminal output** — libcaca (`caca` output device)
- **ALSA** — audio input and output (`-f alsa`), reaching PipeWire and
  PulseAudio through ALSA's `default`, `pipewire` and `pulse` devices
- **Video capture** — V4L2 cameras and capture cards (`-f v4l2`, through
  libv4l2), IEEE 1394 cameras (libdc1394)
- **Hardware acceleration** (x86_64 and ARM64) — VA-API decoding and
  encoding (`-hwaccel vaapi`, `h264_vaapi`, `hevc_vaapi`, …) and Vulkan
  (`-hwaccel vulkan`, `-init_hw_device vulkan`), through the graphics drivers
  already installed on the system. Without them the binary works in software,
  as before. `LIBVA_DRIVERS_PATH` and `LIBVA_DRIVER_NAME` pick another VA-API
  driver; Vulkan's validation layers (`debug=`) are not available.

### macOS only

- **VideoToolbox** — hardware H.264, HEVC and ProRes encoding
  (`h264_videotoolbox`, `hevc_videotoolbox`, `prores_videotoolbox`),
  hardware decoding (`-hwaccel videotoolbox`) and the `scale_vt` filter
- **AudioToolbox** — AAC, ALAC and iLBC encoders (`aac_at`, `alac_at`,
  `ilbc_at`) and audio output (`-f audiotoolbox`)
- **AVFoundation** — camera, microphone and screen capture (`-f avfoundation`)
- **Core Image** — the `coreimage` filter and `coreimagesrc` source
- **x11grab** — X11 screen capture via libxcb, from an X server such as XQuartz

### Windows only

These use the graphics and media interfaces built into Windows, so they need
no extra driver package:

- **Hardware decoding** — DXVA2, D3D11VA and D3D12VA (`-hwaccel dxva2`,
  `-hwaccel d3d11va`, `-hwaccel d3d12va`) and the `scale_d3d11` filter
- **Hardware encoding** — D3D12 (`h264_d3d12va`, `hevc_d3d12va`) and Media
  Foundation (`h264_mf`, `hevc_mf`, `av1_mf`), which uses the GPU's encoder
  when there is one; without a GPU encoder, `h264_mf` falls back to Windows'
  own software H.264 encoder
- **Media Foundation audio** — AAC, AC-3 and MP3 encoders (`aac_mf`,
  `ac3_mf`, `mp3_mf`)
- **Capture** — cameras and microphones (`-f dshow`, `-f vfwcap`), screen
  capture (`-f gdigrab`, and the `ddagrab` source through Desktop
  Duplication)

## Build notes

- **TLS certificates are not checked by default**, as in upstream FFmpeg. With
  `-tls_verify 1` they are checked against the system's CA certificates on
  Linux and macOS. On Windows, and on a system with none installed, the binary
  uses the Mozilla root certificates built into it. `-ca_file` (or the
  `SSL_CERT_FILE` environment variable) selects another bundle.
- **ALSA** on Linux: ALSA's standard configuration is built into the binary,
  so it works without the system's `/usr/share/alsa`. Your own settings in
  `/etc/asound.conf`, `/etc/alsa/conf.d` and `~/.asoundrc` still apply.
- **Not included:** `ffplay`; VDPAU, NVENC, OpenCL, QSV, AMF and libplacebo
  — on macOS and Windows the system's own interfaces above cover hardware
  acceleration, and on Linux VA-API and Vulkan do; plugin hosts (frei0r,
  LADSPA, AviSynth);
  JACK, OpenAL, SDL and OpenGL output; GnuTLS and libsmbclient.
- **Tests:** every build that can run its own binary checks the hand-written
  SIMD routines against FFmpeg's portable C ones — the same comparison
  upstream's `checkasm` does, about 15 000 of them — and then encodes a short
  clip through libaom, SVT-AV1, libvpx, libx264, libx265, libtheora, OpenAPV,
  FFV1, LAME, Opus and Vorbis. CI additionally runs a multi-encoder transcode on each
  platform it can execute, the Windows `.exe` included. The rest of FFmpeg's
  suite (FATE) does not run: nearly all of it needs a 1.35 GB sample archive
  that upstream publishes with no version and no checksum to pin.
