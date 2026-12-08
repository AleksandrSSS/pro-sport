Atlas 0.1.10 — corresponding Windows and Linux source

This snapshot includes uncommitted/local changes used for this release. Atlas
code remains AGPL-3.0-or-later; dependencies retain their licenses. See LICENSE
and legal/THIRD-PARTY-NOTICES.txt. No repository access, NDA or extra purchase is
required to obtain this archive. Recipients retain their license rights.

BUILD ON WINDOWS x64
Install Rust 1.97.1, the Microsoft C++ build tools and Windows SDK. Keep this
directory outside WindowsApps. The locked Rust dependency sources are included
under vendor-registry and .cargo/config.toml enables offline Cargo resolution.

Icons8 PNGs are separately licensed artwork, not standalone downloads in this
source archive. Recover the exact inputs from your matching Atlas executable
or MSIX before building:
  python scripts/recover-licensed-artwork.py PATH_TO_MATCHING_ATLAS_EXE_OR_MSIX
The helper verifies every PNG against legal/assets.json. The files keep their
Icons8 terms and attribution. All program logic and the helper's own code are
provided in preferred editable source form.

In PowerShell, set the release identifiers and build:
  $env:ATLAS_RELEASE_VERSION = '0.1.10'
  $env:ATLAS_SOURCE_URL = 'https://github.com/neondeex/atlas-filemanager/releases/download/v0.1.10/atlas-0.1.10-source.zip'
  cargo build --release --locked --offline -p atlas -p atlas-search-service -p atlas-cloud-extension -p atlas-icon-extension --features free

BUILD ON LINUX x86_64
Use Rust 1.97.1, clang/g++, pkg-config and development packages for ALSA,
Fontconfig, OpenSSL, Vulkan, XCB, Wayland and xkbcommon-x11. Recover the licensed
artwork from the matching Windows executable/MSIX as described above, then:
  export ATLAS_RELEASE_VERSION='0.1.10'
  export ATLAS_SOURCE_URL='https://github.com/neondeex/atlas-filemanager/releases/download/v0.1.10/atlas-0.1.10-source.zip'
  cargo build --release --locked --offline -p atlas -p atlas-search-service -p atlas-cloud-extension -p atlas-icon-extension --features free
All three distribution formats use the same source revision. Edition: free.

The MSIX manifest version for this release is 0.1.10.0. Packaging uses the
official rclone archive pinned by scripts/build-cloud-extension.ps1. That tool
is an independent program and is not relicensed as Atlas. UnRAR.exe is likewise
an unmodified independent tool with its own notices.

The archive's source-file hashes are recorded in SOURCE-FILES.json. Do not add
credentials, private configuration, profiling data or unrelated reference repos.
Source download: https://github.com/neondeex/atlas-filemanager/releases/download/v0.1.10/atlas-0.1.10-source.zip
Contact: support@modhyt.org
