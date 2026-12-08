# Third-party notices

The Inlav Apps include the open-source components below. Each one is licensed to you under
its own licence, listed here. Full licence texts that must accompany the software are in the
[`licenses/`](licenses/) folder; for the permissive (MIT / BSD / Apache) licences the
notice and a link to the project are given here.

## FFmpeg — in Reel and Play
- Build: FFmpeg 4.4.1 "full_build" by Gyan Doshi (www.gyan.dev), configured with
  `--enable-gpl --enable-version3` (includes libx264, libx265, libsvtav1, libvpx, libmp3lame).
- Licence: **GNU General Public License v3.0** — see `licenses/GPL-3.0_FFmpeg.txt`.
- FFmpeg is shipped as a separate program (`ffmpeg.exe`) that the apps unpack and run; it is
  not linked into the apps.
- Source code: FFmpeg 4.4.1 — https://ffmpeg.org/releases/ffmpeg-4.4.1.tar.xz ;
  build information and component list — https://www.gyan.dev/ffmpeg/builds/ .
- **Written offer:** for at least three years from the date of each release, the author
  will provide the complete corresponding source code of the FFmpeg binary included in the
  apps, at no charge beyond the cost of delivery, to anyone who asks via https://inlav.net
  (contact section).
- Copyright (c) the FFmpeg developers and the authors of the included libraries.

## ImageMagick / Magick.NET — in Image Converter and Play
- Magick.NET (Dirk Lemstra) — Apache License 2.0 — https://github.com/dlemstra/Magick.NET
  (see `licenses/Apache-2.0_Magick.NET.txt`).
- ImageMagick (ImageMagick Studio LLC) — ImageMagick License — https://imagemagick.org/script/license.php

## ONNX Runtime + DirectML — in Image Converter and Play
- Microsoft.ML.OnnxRuntime.DirectML 1.24 — MIT License, Copyright (c) Microsoft Corporation —
  https://github.com/microsoft/onnxruntime
- DirectML redistributable — Microsoft Software License Terms — https://www.nuget.org/packages/Microsoft.AI.DirectML

## Real-ESRGAN model — in Image Converter and Play
- Real-ESRGAN x4 weights, converted to ONNX — BSD 3-Clause License,
  Copyright (c) 2021 Xintao Wang — https://github.com/xinntao/Real-ESRGAN

## three.js — in Orbit
- MIT License, Copyright (c) 2010-2026 three.js authors — https://github.com/mrdoob/three.js

## rhino3dm — in Orbit
- MIT License, Copyright (c) Robert McNeel & Associates — https://github.com/mcneel/rhino3dm

## occt-import-js and Open CASCADE Technology — in Orbit
- occt-import-js (Viktor Kovacs) — GNU LGPL v2.1 — https://github.com/kovacsv/occt-import-js
  (see `licenses/LGPL-2.1_occt-import-js.txt`).
- Open CASCADE Technology — GNU LGPL v2.1 with the OCCT exception — https://dev.opencascade.org
  (see `licenses/LGPL-2.1_OpenCASCADE.txt`).
- These are loaded as separate WebAssembly/JavaScript files and are used unmodified; their
  source code is available at the links above.

## LibreHardwareMonitor — in Render Monitor
- LibreHardwareMonitorLib 0.9.6 — Mozilla Public License 2.0 —
  https://github.com/LibreHardwareMonitor/LibreHardwareMonitor (see `licenses/MPL-2.0_LibreHardwareMonitor.txt`).
  Used unmodified; source code at the link. Includes PawnIO modules and RAMSPDToolkit under
  their own licences, available from their projects.

## QRCoder — in Render Monitor
- MIT License, Copyright (c) Raffael Herrmann — https://github.com/codebude/QRCoder

## Anthropic C# SDK — in PipeFlow
- MIT License, Copyright (c) Anthropic — https://github.com/anthropics/anthropic-sdk-csharp

## Microsoft WebView2 SDK — in Orbit, PipeFlow and Render Monitor
- Microsoft WebView2 SDK, redistributable under the Microsoft Software License Terms —
  https://www.nuget.org/packages/Microsoft.Web.WebView2 . The WebView2 Runtime itself is part
  of Windows 10/11 and is not included.

## Fonts — in all apps
- Archivo — Copyright 2020 The Archivo Project Authors (https://github.com/Omnibus-Type/Archivo)
- IBM Plex Mono — Copyright © 2017 IBM Corp. with Reserved Font Name "Plex"
- Both under the SIL Open Font License 1.1 — see `licenses/OFL-1.1_Archivo_IBM-Plex-Mono.txt`.

## Not included
- rclone (used by Vault for cloud backups) is not shipped with the app; Vault offers to install
  it from the official source with winget. rclone is MIT-licensed — https://rclone.org
- Codec note: some formats the apps can encode (for example H.264/HEVC) may be covered by
  patents in some countries. Users are responsible for any licences their own use may need.
