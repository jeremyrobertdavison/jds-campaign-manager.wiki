> **Documentation status:** Based on the v0.4.0 feature documentation on `main` and the published v0.4.1 release. Instructions have not been independently walked through in the installed application. JDCM is alpha software.

# Installation and system requirements

## Supported environment

The current distribution target is Windows x64. Linux and macOS packages are future objectives; no minimum CPU, memory or disk specification has been formally verified here.

## Install a published build

1. Open [GitHub Releases](https://github.com/jeremyrobertdavison/jds-campaign-manager/releases).
2. Select the release you intend to use. The v0.4.1 release lists `JDCM-Setup-0.4.1-x64.msi` under Assets.
3. Download the MSI from the official repository and run it. Alpha installers may be unsigned; do not disable Windows security protections.
4. Launch JD's Campaign Manager from Windows after installation.

The installed application bundles its runtime. You do not need Git, Node.js or a separate SQLite installation to use it.

## Updating safely

Before installing a newer version, create and inspect a full `.jdcbak` backup and copy it to separate storage. Database migrations can make data incompatible with older application builds. Do not use an older build to open an upgraded database; use an appropriate pre-upgrade backup and separate environment instead.

For building from source, see [Windows build documentation](https://github.com/jeremyrobertdavison/jds-campaign-manager/blob/main/docs/BUILD_WINDOWS.md).
