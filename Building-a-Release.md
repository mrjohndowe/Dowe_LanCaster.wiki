# Building a Release

Dowe LanCaster 0.8.0 has four release-related outputs: the portable Windows ZIP, the Roku receiver ZIP, an Inno Setup installer, and a portable Git checkpoint bundle.

## Portable Windows and Roku build

Close any running instance, then run:

```powershell
.\BUILD-RELEASE.cmd
```

The underlying release script:

1. Requires the .NET SDK.
2. installs FFmpeg and yt-dlp when missing.
3. Packages the Roku receiver.
4. Publishes a self-contained Windows x64 .NET 8 application.
5. Copies FFmpeg, ffprobe, optional ffplay, yt-dlp, the Roku ZIP, resources, and startup instructions.
6. Compresses `dist\DoweLanCaster-Windows-x64.zip`.

Artifacts:

- `dist\DoweLanCaster-Windows-x64.zip`
- `dist\DoweLanCaster-Roku.zip`

## Installer

`installer\DoweLanCaster.iss` creates a modern 64-bit Windows installer under `release-assets`. It installs from `release-build`, creates Start-menu integration, offers a desktop shortcut, registers uninstall information, requests administrator privileges, closes the running application when needed, and can launch it after setup.

Important: the installer definition currently defaults to 0.7.0. Override or update that value to 0.8.0 before compiling a v0.8.0 installer.

## ClickOnce and project metadata

The ClickOnce profile is configured for release, Windows x64, self-contained deployment, and application version 0.8.0 with revision 3 in the current working tree.

The project embeds product identity, icon, author, description, repository URL, package tags, release notes, readme, logo, and proprietary license metadata. Validate these values before publication.

## Continuous integration

The `Build Dowe LanCaster` workflow runs on Windows for main/master pushes, pull requests, and manual dispatch. It uploads:

- `DoweLanCaster-Windows-x64`
- `DoweLanCaster-Roku`

The workflow builds artifacts but does not itself publish a tagged GitHub Release.

## Git checkpoint

The v0.8.0 checkpoint records tag `v0.8.0` and includes `DoweLanCaster-v0.8.0.bundle`. Verify the documented checkpoint commit, tag, bundle integrity, and CHECKPOINT-HASH before distributing it.

## Release checklist

- Align project Version, AssemblyVersion, and FileVersion.
- Align the Roku manifest.
- Align the Inno Setup version; never rely on the stale fallback.
- Align ClickOnce application version/revision.
- Update README, startup instructions, release notes, checkpoint documentation, tag, and bundle.
- Restore dependencies and produce fresh portable artifacts.
- Test the complete matrix in [Development](Development).
- Verify icon, intro resources, tools, receiver ZIP, license, readme, and logo in the package.
- Test the portable ZIP and installer on a clean Windows x64 environment.
- Re-sideload and test the current Roku receiver.
- Verify voice recognition and theme persistence.
- Publish GitHub Release assets as a separate maintainer action.

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.15](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.15) · Windows app `0.9.5.15` · Roku receiver `0.9.15` · Updated 2026-09-02 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
