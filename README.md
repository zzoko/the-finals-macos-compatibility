# THE FINALS for macOS

> [!NOTE]
> **Installer 0.2.0-alpha5** · Last updated 27 December 2026
>
> This is an unofficial, community-maintained compatibility patch. Updates to the game, macOS or CrossOver can break compatibility.

## Requirements

| Component | Supported setup |
| --- | --- |
| **Mac** | Apple Silicon · macOS 27.2, 27.2.1, 27.3, 27.3.1 with matching Rosetta |
| **CrossOver** | 26.3 or Preview 2026.12.23 |
| **Steam** | THE FINALS installed in a 64-bit CrossOver bottle or in native Steam with NotProton 1.3.3 |

## Installation

1. Download and extract the latest installer ZIP from **Releases**. Quit Steam, then open the installer.
2. Select your Steam setup and CrossOver version, click **Install** and follow the launch instructions.

## Game-specific information

- The installer includes the Season 12 skin rendering fix, so you don’t need a separate download.

<details>
<summary><strong>README</strong> · Setup, launch and troubleshooting</summary>

### First launch

If macOS blocks the installer, check the ZIP against the SHA-256 checksum for your release. If you trust the download, choose **System Settings → Privacy & Security → Open Anyway**.

- **CrossOver bottle** — Close all apps in the bottle before installing. Afterwards, open **THE FINALS (Patched)** in that bottle.
- **Native Steam** — Prepare the matching X86 / Rosetta runner in NotProton. Newer patch versions must pass the same file checks. Restart Steam, open **THE FINALS → Properties → Compatibility** and select the game’s tool for your CrossOver version.

### Maintenance

The installer keeps a separate runtime and leaves your original CrossOver app and game files in place. Run it again to update. Under **Advanced**, you can verify the installation, restore or remove the launcher, or export the package with source and licenses.

If graphics freezes keep recurring, quit the game and choose **Advanced → Clear shader cache**. Shaders rebuild the next time you play.

[Earlier ARC Raiders setup video](https://www.youtube.com/watch?v=5emn-mqPV5A) · This guide shows the previous Terminal installer. Use the app instructions above for this version.

</details>

<details>
<summary><strong>Changelog</strong></summary>

**0.2.0-alpha5**

- Addresses a CrossOver Preview hang that can occur during gameplay when a window closes.

**0.2.0-alpha4**

- Adds macOS 27.3.1 support with the Wine performance optimization.

**0.2.0-alpha3**

- Updates CrossOver Preview to 2026.12.23 (27.0.0.41531). CrossOver 26.3 remains supported.
- Updates native Steam support to NotProton 1.3.3. The installer flags newer 1.3.x versions and accepts them only if the launcher and runner files match.

**0.2.0-alpha2**

- Fixes a startup freeze on CrossOver Preview 2026.12.11 when the game updates a transparent window.
- Native Steam now hides the extra launcher and splash icons once the game window opens. To keep them visible, add `NOTPROTON_KEEP_LAUNCHER_TILES=1` before `%command%` in Steam launch options.

**0.2.0-alpha1**

- Combines the installation options in one native macOS app.
- Requires a supported macOS and Rosetta combination for the Wine performance optimization.

**0.1.0-alpha13**

- Adds support for CrossOver Preview 2026.12.11 (27.0.0.41428) and keeps CrossOver 26.3 support.
- Updates native Steam integration to NotProton 1.3.1.
- Enables the improved Wine performance optimization on macOS 27.3.

**0.1.0-alpha12.4 (12 November 2026)**

- Updates native Steam integration to NotProton 1.2.6, which restores graphics controls for custom compatibility tools.
- Uses the Preview release date in download and Steam tool names.
- Clarifies the required X86 / Rosetta Preview download and macOS approval steps.

**0.1.0-alpha12.3 (12 November 2026)**

- Fixes initialization and shader-converter startup failures with CrossOver Preview 20261111.
- Restores startup after the game update renamed its inner executables. CPU, memory/TLS and skin corrections now cover the updated names.
- Preview downloads now target CrossOver Preview 20261111 (27.0.0.41303). Stable remains CrossOver 26.3.
- Native Steam integration updated to NotProton 1.2.5, preserving graphics and synchronization settings.
- Retains the Wine performance optimization on macOS 27.2.1.

**0.1.0-alpha11 (7 November 2026)**

- Clearer installer selection and confirmation across all downloads.
- CrossOver bottle installers now find custom bottle and Windows Steam locations.
- Thanks to [@alex-paradeyev](https://github.com/alex-paradeyev) for the installer contribution in [ARC Raiders #8](https://github.com/zzoko/arc-raiders-macos-compatibility/pull/8).

**0.1.0-alpha10 (5 November 2026)**

- Reduces CPU overhead from frequent system calls while preserving Wine's normal results and instrumentation callbacks.
- Thanks to [@NidaleNieve](https://github.com/NidaleNieve) for the original ARC Raiders performance report and investigation in [#3](https://github.com/zzoko/arc-raiders-macos-compatibility/pull/3), which led to this improvement.

**0.1.0-alpha9.1 — NotProton downloads (30 October 2026)**

- NotProton integration updated to 1.2.3.
- Fixed settings priority: explicit launch options, then saved settings, then fallback defaults. AVX2, MSync and graphics choices are respected.
- Runtime, skin correction and bottle launch behavior are unchanged.

**0.1.0-alpha8 (27 October 2026)**

- Replaced the M5-only shader-hash recipes with automatic structural detection, intended to recognize the same affected curve on other GPU families.
- The same single installer includes the prebuilt component; no developer tools are required.
- Unrecognized shader layouts keep their original behavior.

**0.1.0-alpha7 — Preview downloads (26 October 2026)**

- Updated Preview graphics defaults.
- Added shader-cache recovery guidance. CrossOver 26.3 downloads remain at alpha6.

**0.1.0-alpha6 (October 2026)**

- Preview downloads now target **CrossOver Preview 20261015 (27.0.0.41073)**, which official NotProton supports (the previous July Preview build was not).
- NotProton downloads now require **NotProton 1.2.1**.
- Extended the S12 skin correction to this Preview build using the original M5-specific shader recipes. CrossOver 26.3 keeps its existing correction.
- **Fixed:** freezes after long play caused by an oversized D3DMetal shader cache: the launcher clears the cache once after such a hang, and `Install.command` has a new **5 Clear D3DMetal shader cache** option.
- The Steam compatibility tool is now simply named **THE FINALS - CrossOver &lt;version&gt;**.

</details>

## Support

<p>
  <a href="https://ko-fi.com/andreiii22"><img src="docs/images/support-kofi.svg" alt="Support on Ko-fi" width="200"></a>&nbsp;
  <a href="https://github.com/sponsors/zzoko"><img src="docs/images/github-sponsors.svg" alt="Support through GitHub Sponsors" width="200"></a>
</p>
