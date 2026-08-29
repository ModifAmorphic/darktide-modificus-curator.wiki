# Installation

Modificus Curator is available for 64-bit Windows and 64-bit Linux. The Windows installer and the Linux AppImage are the recommended paths; both can update themselves from inside Curator. All downloads are published on the [releases page](https://github.com/ModifAmorphic/darktide-modificus-curator/releases).

## Requirements

- A 64-bit Windows PC or a 64-bit Linux system (the Steam Deck works; see [Steam Deck](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Steam-Deck)).
- Steam, with Warhammer 40,000: Darktide installed.
- Some downloads include .NET 10, while others require it to be installed separately:
  - Windows installer: nothing to install manually. The installer downloads the .NET 10 runtime automatically if your PC doesn't have it.
  - Windows portable ZIP: you need the [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) installed first.
  - Linux AppImage: nothing extra. It is self-contained.
  - Linux standalone tarball: you need the [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0).

## Windows

### Installer (Recommended)

1. Download `modificus-curator-setup.exe` from the [latest release](https://github.com/ModifAmorphic/darktide-modificus-curator/releases/latest).
2. Run it. The installer completes on its own; there is no setup wizard to step through.

**SmartScreen note:** the installer is not code-signed, so Windows may show "Windows protected your PC". If you downloaded the file from the official GitHub releases page, choose **More info** and then **Run anyway**.

This install supports in-app updates: Curator can download and install its own new versions (see [Updates](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Updates)).

### Portable ZIP

1. Download `curator-<version>-windows-x64.zip` from the releases page.
2. Extract it anywhere you like.
3. Run `app\Modificus.Curator.exe`.

The ZIP build requires the [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) and does not include in-app updates; to update, download and extract a newer ZIP.

## Linux

### AppImage (Recommended)

Open a terminal and run the installer script:

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/install.sh | sh
```

To install the latest prerelease instead of stable, add `--prerelease`:

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/install.sh | sh -s -- --prerelease
```

The script installs entirely under your own user account (no root):

- AppImage at `~/.local/share/Modificus Curator/appimage/Modificus.Curator.AppImage`
- a **Modificus Curator** desktop entry and icon, so it appears in your applications menu
- the `modificus-curator` command in `~/.local/bin` (make sure that directory is on your PATH, or start the AppImage directly)

The AppImage is self-contained and supports in-app updates.

### Standalone Tarball

The standalone build is a plain `app/` + `relay/` directory tree, useful if you prefer no AppImage. It requires the [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (the installer warns if it is missing). To install it under `~/.local/share/Modificus Curator` with the same `modificus-curator` command link:

```sh
curl https://raw.githubusercontent.com/ModifAmorphic/darktide-modificus-curator/main/scripts/install-standalone.sh | sh
```

The standalone build does not include in-app updates; to update, re-run the installer script or download a newer tarball.

When Curator is installed, continue with [Getting Started](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Getting-Started) for first-run setup, your first profile, and your first modded launch. To remove Curator later, see [Uninstalling and User Data](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Uninstalling-and-User-Data).
