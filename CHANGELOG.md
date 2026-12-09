# Changelog

## [Unreleased]

### Added

- Built with every library of nixpkgs' `ffmpeg-full` that works in a
  self-contained binary. New encoders: openh264, kvazaar, rav1e, vvenc
  (H.266), xeve (MPEG-5 EVC), xavs and xavs2, shine, vo-amrwbenc, gsm, ilbc,
  codec2 and lc3; new decoders: xevd, davs2, uavs3d, lcevc-dec and modplug.
  Also JPEG XL (libjxl), ICC profiles (lcms2), OpenColorIO, ARIB subtitles,
  unprotected DVDs (`dvdvideo`), VMAF, ZeroMQ commands, speech to text (`whisper`), text
  to speech (`flite`), HAP (snappy) and `drawvg`. On Linux, V4L2 and
  IEEE 1394 capture.
- Hardware acceleration on Linux x86_64 and ARM64: VA-API and Vulkan, through
  the graphics drivers already installed on the system (`-hwaccel vaapi`,
  `-hwaccel vulkan`). Without them the binary still runs, in software.

### Fixed

- The README said the only hardware acceleration was VideoToolbox on macOS.
  The Windows binary has DXVA2, D3D11VA and D3D12VA decoding, D3D12
  and Media Foundation encoding, and DirectShow, GDI and Desktop Duplication
  capture; the README now lists them.

- On Linux, ALSA input and output (`-f alsa`) did not work: they stopped with
  `Cannot access file …/alsa.conf`, because the binary looked for ALSA's
  configuration in a directory that only existed on the build machine. That
  configuration is now built into the binary, and the `default`, `pipewire`
  and `pulse` devices reach PipeWire or PulseAudio, as on a desktop where
  ALSA routes through them. `/etc/asound.conf`, `/etc/alsa/conf.d` and
  `~/.asoundrc` still apply.

- On Linux x86_64, i686 and aarch64, `libx265` ignored NUMA: on a machine
  with several NUMA nodes it ran one thread pool across all of them instead of
  one per node. NUMA support is back, as in nixpkgs.

- Built with Nix, the cross-compiled binaries (Linux i686 and armv7l among
  them) kept the build machine's C compiler as a runtime dependency, because
  the build configuration `-version` prints named its path. The downloadable
  release binaries were not affected.

## [8.1.2-1] - 2026-09-26

### Added

- Builds now verify their own optimized code: on every platform where the build
  can run the binary it produces, each hand-written SIMD routine is checked
  against FFmpeg's portable C version of the same operation, roughly 15 000
  comparisons. Nothing changes for you unless one disagrees, in which case the
  build stops instead of shipping.
- On Linux, hostnames in URLs (`http://`, `rtmp://`, `srt://`, …) now resolve
  on a machine whose DNS resolver is missing or unreachable — Android, or a
  container with no `/etc/resolv.conf` — once you point unpins at a name server.

### Changed

- Updated to FFmpeg 8.1.2.
- TLS (`https://`, `rtmps://`, …) now uses OpenSSL instead of mbedtls.

### Fixed

- `-tls_verify 1` rejected every server, even with a valid certificate, unless
  `-ca_file` was also given: the binary did not read the system's CA
  certificates. It now uses them on Linux and macOS, and the Mozilla root
  certificates built into the binary on Windows and on a system with none
  installed.
- `drawtext` without `fontfile=` failed on macOS and Windows with "Cannot find
  a valid font for the family Sans": the binary only looked for fonts in a
  folder that exists on the machine that built it. When no fontconfig
  configuration is installed it now uses the system's font folders — on
  Windows the system and per-user Fonts folders, on macOS `/System/Library/Fonts`
  and `/Library/Fonts`.
- On Windows, `-c:v libtheora` wrote a broken stream: past the first frame,
  players and decoders reported errors ("error in unpack_block_qpis").
- The Linux ppc64le binary encoded broken video with `-c:v libx264`: a short
  clip came out at a fraction of the quality at four times the size. The
  rebuilt binary encodes it like the other platforms. Measured under emulation.
