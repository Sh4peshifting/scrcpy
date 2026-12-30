Experimental scrcpy fork based on [v5.2](https://github.com/Genymobile/scrcpy/releases/tag/v5.2),
synced through [04ef9f6](https://github.com/Genymobile/scrcpy/commit/04ef9f60945843dd14b3a10ae8c1c6d40d71a224).

### Changes since v5.0.1-secure.1

- Incorporates [v5.1](https://github.com/Genymobile/scrcpy/releases/tag/v5.1)
  improvements to recording, hardware decoding fallback, manual rotation and
  window sizing on high-DPI displays.
- Includes the upstream virtual display options `--vd-name` and
  `--vd-desktop-mode`, the Quest 1 capture fix and shell completion fixes.
- Retains opt-in `--capture-secure` for existing displays on rooted Android 12+
  devices. This mode cannot be combined with `--new-display`.

### Windows quick start

Extract the complete Windows ZIP and run:

```powershell
.\scrcpy.exe --capture-secure
```

Approve Shell root access on the device. Use `--no-audio` if audio capture fails
on your ROM. Without the flag, normal scrcpy behavior applies.

Built on GitHub Actions with C sanitizers, Java checks and pixel comparisons on
rooted Android 12, 13, 14, 15 and 16 emulators. Emulator coverage does not guarantee
physical-device, root-manager, audio or hardware DRM compatibility. Android 14+
uses hidden interfaces which may differ on OEM or future releases.

Assets: Windows x64 portable ZIP, Linux x86_64 archive, matching Android server,
and SHA-256 checksums. No local build environment is required.

This is an independent experimental prerelease, not an official Genymobile build.
See the [secure capture documentation](https://github.com/Sh4peshifting/scrcpy/blob/secure-capture/doc/secure-capture.md).
