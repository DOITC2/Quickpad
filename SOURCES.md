# Third-party source information · Quickpad 1.6.0

Quickpad for Windows x64 uses the unmodified [Electron 45.7.0 runtime](https://github.com/electron/electron/releases/tag/v45.7.0). The proprietary Quickpad terms do not restrict rights under the original third-party licenses.

## FFmpeg

Quickpad uses code from [FFmpeg](https://ffmpeg.org/) under the GNU Lesser General Public License, version 2.1 or later. See [the license](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) and COPYING.LGPLv2.1 in the source archive.

[Download the FFmpeg source, Electron patches and build settings](https://github.com/DOITC2/Quickpad/releases/download/v1.6.0/Quickpad-1.6.0-ffmpeg-source.zip).

- Electron's [DEPS](https://github.com/electron/electron/blob/v45.7.0/DEPS) selects [Chromium 156.0.8078.129](https://chromium.googlesource.com/chromium/src/+/156.0.8078.129/).
- Chromium's [DEPS](https://chromium.googlesource.com/chromium/src/+/156.0.8078.129/DEPS) selects [FFmpeg revision 9db86ce5b5b454dfc96c435f9f0723012980c37f](https://chromium.googlesource.com/chromium/third_party/ffmpeg/+/9db86ce5b5b454dfc96c435f9f0723012980c37f/).
- The source zip contains the upstream tarball, Electron DEPS, GN release settings, and [patches in application order](https://github.com/electron/electron/tree/v45.7.0/patches/ffmpeg). The application developer made no additional changes to FFmpeg.
- For a source build use the [Electron build instructions](https://github.com/electron/electron/blob/v45.7.0/docs/development/build-instructions-gn.md) for tag v45.7.0 and Windows x64. The tarball corresponds to src/third_party/ffmpeg before applying the Electron patches listed in .patches. The normal Electron sync applies the patches. Use the release GN settings and the ffmpeg target. The shared ffmpeg.dll is separate from app.asar. A compatible replacement can be used with the extracted Windows runtime.
- SHA-256 of the shipped ffmpeg.dll is `4dd4b5d353bd7e9e52b3f8fb14e5e3b3bf3671f24b5f1481cd2c784e4dc300c9`.

## Other components

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the [complete bundled Electron and Chromium license notices](https://github.com/DOITC2/Quickpad/releases/download/v1.6.0/Quickpad-1.6.0-notices.zip). The Chromium credits cover multiple platforms and optional components.

Source for Chromium and its bundled components, including MPL-covered files, is available from the [Chromium source tree](https://chromium.googlesource.com/chromium/src/+/156.0.8078.129/third_party/) and the external revisions pinned in [DEPS](https://chromium.googlesource.com/chromium/src/+/156.0.8078.129/DEPS). See also the [Electron source and patches](https://github.com/electron/electron/tree/v45.7.0), [Node.js 24.23.0](https://github.com/nodejs/node/tree/v24.23.0), [node-pty 1.1.0](https://www.npmjs.com/package/node-pty/v/1.1.0) and [Microsoft Terminal](https://github.com/microsoft/terminal).
