# Third-party notices

The Inlav Apps include the open-source components below. Each one is licensed to you under
its own licence, listed here. The full licence texts are in the [`licenses/`](licenses/) folder
and inside every app (About window, F1).

## .NET runtime and Windows Forms — in all apps except Inlav Screenshot
- MIT License, Copyright (c) .NET Foundation and Contributors — https://github.com/dotnet/runtime ,
  https://github.com/dotnet/winforms (see `licenses/MIT_.NET.txt` and `licenses/NOTICES_.NET-runtime.txt`).
- Includes, where used, System.Management, System.IO.Ports, System.IO.FileSystem.AccessControl,
  System.Numerics.Tensors, System.Security.Cryptography.ProtectedData and
  Microsoft.Extensions.AI.Abstractions (all MIT, Copyright (c) Microsoft Corporation).
- Inlav Screenshot uses the .NET Desktop Runtime installed on the computer and does not include it.

## FFmpeg — in Inlav Record and Inlav Player
- Build: FFmpeg 4.4.1 "full_build" by Gyan Doshi (www.gyan.dev), configured with
  `--enable-gpl --enable-version3` (includes libx264, libx265, libsvtav1, libvpx, libmp3lame).
- Licence: **GNU General Public License v3.0** — see `licenses/GPL-3.0.txt`.
- FFmpeg is shipped as a separate program (`ffmpeg.exe`) that the apps unpack and run; it is
  not linked into the apps.
- Source code: FFmpeg 4.4.1 — https://ffmpeg.org/releases/ffmpeg-4.4.1.tar.xz ;
  build information and component list — https://www.gyan.dev/ffmpeg/builds/ .
- **Written offer:** for at least three years from the date of each release, the author
  will provide the complete corresponding source code of the FFmpeg binary included in the
  apps, at no charge beyond the cost of delivery, to anyone who asks via https://inlav.net
  (contact section).
- Copyright (c) the FFmpeg developers and the authors of the included libraries.

## ImageMagick / Magick.NET — in Inlav Convert and Inlav Player
- Magick.NET 15.0 — Apache License 2.0, Copyright 2013-2026 Dirk Lemstra — https://github.com/dlemstra/Magick.NET
  (see `licenses/Apache-2.0.txt`).
- ImageMagick — ImageMagick License, Copyright 1999 ImageMagick Studio LLC — https://imagemagick.org/script/license.php
- ImageMagick's delegate libraries, each under its own licence: full list and texts in
  `licenses/NOTICES_Magick.NET-ImageMagick.txt`.

## ONNX Runtime + DirectML — in Inlav Convert and Inlav Player
- ONNX Runtime 1.24 — MIT License, Copyright (c) Microsoft Corporation — https://github.com/microsoft/onnxruntime
  (see `licenses/MIT_ONNX-Runtime.txt` and `licenses/NOTICES_ONNX-Runtime.txt`).
- DirectML 1.15 redistributable — Microsoft Software License Terms — https://www.nuget.org/packages/Microsoft.AI.DirectML
  (see `licenses/LICENSE_DirectML.txt` and `licenses/NOTICES_DirectML.txt`).

## Real-ESRGAN model — in Inlav Convert and Inlav Player
- Real-ESRGAN x4plus weights — BSD 3-Clause License, Copyright (c) 2021, Xintao Wang —
  https://github.com/xinntao/Real-ESRGAN (see `licenses/BSD-3-Clause_Real-ESRGAN.txt`).
  The official `RealESRGAN_x4plus.pth` (SHA-256 4fa0d38905f75ac06eb49a7951b426670021be3018265fd191d2125df9d682f1),
  converted to ONNX without changes to the weights.

## three.js — in Inlav View
- three.js r187 — MIT License, Copyright © 2010-2026 three.js authors — https://github.com/mrdoob/three.js
  (see `licenses/MIT_three.js.txt`).
- Libraries bundled with the three.js add-ons:
  Draco decoder (Google, Apache 2.0), Basis Universal transcoder (Binomial LLC, Apache 2.0),
  Chevrotain (Apache 2.0), fflate (Arjun Barrett, MIT), meshoptimizer (Arseny Kapoulkine, MIT),
  zstddec and ktx-parse (Don McCurdy, MIT), UTIF.js (Photopea, MIT), lil-gui (George Michael Brower, MIT),
  tween.js (MIT), stats.js (Mr.doob, MIT), WebXR motion-controllers (MIT), SculptGL helpers
  (Stéphane Ginier, MIT), potpack (Mapbox, ISC), MikkTSpace JavaScript port (Morten S. Mikkelsen, zlib).
  Licence texts: `licenses/Apache-2.0.txt`, `licenses/MIT.txt`, `licenses/ISC.txt`, `licenses/Zlib.txt`.

## rhino3dm — in Inlav View
- MIT License, Copyright (c) Robert McNeel & Associates — https://github.com/mcneel/rhino3dm

## occt-import-js and Open CASCADE Technology — in Inlav View
- occt-import-js (Viktor Kovacs) — GNU LGPL v2.1 — https://github.com/kovacsv/occt-import-js
  (see `licenses/LGPL-2.1_occt-import-js.txt`).
- Open CASCADE Technology — GNU LGPL v2.1 with the OCCT exception — https://dev.opencascade.org
  (see `licenses/LGPL-2.1_OpenCASCADE.txt`).
- These are loaded as separate WebAssembly/JavaScript files and are used unmodified; their
  source code is available at the links above.

## LibreHardwareMonitor — in Inlav Monitor
- LibreHardwareMonitorLib 0.9.6 — Mozilla Public License 2.0 —
  https://github.com/LibreHardwareMonitor/LibreHardwareMonitor (see `licenses/MPL-2.0.txt`).
- Its dependencies BlackSharp, DiskInfoToolkit and RAMSPDToolkit (Florian K.) — Mozilla Public License 2.0 —
  https://github.com/Blacktempel .
- PawnIO modules (compiled modules shipped inside LibreHardwareMonitorLib) — GNU LGPL v2.1,
  Copyright (c) namazso — https://github.com/namazso/PawnIO.Modules (see `licenses/LGPL-2.1_PawnIO.txt`).
  Written offer: for at least three years from the date of each release, the author will provide their
  complete corresponding source code, at no charge beyond the cost of delivery, to anyone who asks via
  https://inlav.net (contact section).
- All used unmodified; source code at the links.

## HidSharp — in Inlav Monitor
- HidSharp 2.6 — Apache License 2.0, Copyright 2010-2025 James F. Bellinger — https://software.seekye.com/hidsharp
  (see `licenses/Apache-2.0_HidSharp.txt`).

## QRCoder — in Inlav Monitor
- MIT License, Copyright (c) 2013-2018 Raffael Herrmann — https://github.com/codebude/QRCoder

## Mono.Posix.NETStandard — in Inlav Monitor
- MIT License, Copyright (c) Microsoft Corporation — https://github.com/mono/mono

## Anthropic C# SDK — in Inlav Pipeline (coming soon)
- Anthropic 13.3 — Apache License 2.0, Copyright 2023 Anthropic, PBC —
  https://github.com/anthropics/anthropic-sdk-csharp (see `licenses/Apache-2.0_Anthropic-SDK.txt`).

## Microsoft WebView2 SDK — in Inlav Pipeline, Inlav View and Inlav Monitor
- Copyright (C) Microsoft Corporation, BSD-style licence — https://aka.ms/webview
  (see `licenses/LICENSE_WebView2-SDK.txt` and `licenses/NOTICES_WebView2-SDK.txt`).
  The WebView2 Runtime itself is part of Windows 10/11 and is not included.

## Fonts — in all apps
- Archivo — Copyright 2020 The Archivo Project Authors (https://github.com/Omnibus-Type/Archivo)
- IBM Plex Mono — Copyright © 2017 IBM Corp. with Reserved Font Name "Plex"
- Both under the SIL Open Font License 1.1 — see `licenses/OFL-1.1.txt`.
- IBM Plex Mono is included as the original, unmodified files. The web interfaces use a Latin subset
  of Archivo (a Modified Version under the OFL; Archivo has no Reserved Font Name).

## Not included
- rclone (used by Inlav Backup for cloud backups) is not shipped with the app; Inlav Backup offers to
  install it from the official source with winget. rclone is MIT-licensed, Copyright (c) 2012 Nick Craig-Wood — https://rclone.org
- Codec note: some formats the apps can encode (for example H.264/HEVC) may be covered by
  patents in some countries. Users are responsible for any licences their own use may need.
