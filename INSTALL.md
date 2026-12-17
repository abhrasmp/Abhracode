# Install Abhracode on Windows

[← Abhracode home](README.md)

> **Pre-release.** The public installer is currently unavailable. Use this guide when a signed stable release appears.

## Before you start

Use a Windows 11 x64 build listed in the release notes. Check the prerequisites for that release. The current installation plan uses .NET 11 Desktop Runtime x64, Microsoft Edge WebView2 Evergreen x64, Git for Windows x64, and a local NTFS workspace. Obtain prerequisites from their official vendors.

## Download, verify, and install

1. Open [Abhracode Releases](https://github.com/abhrasmp/Abhracode/releases). Select a stable version tagged `v…`. Tags beginning with `update-` carry update metadata. Use the x64 MSI under the stable version’s assets.
2. Check the MSI’s SHA-256 against `SHA256SUMS.txt` from the same release. In PowerShell, use `Get-FileHash -Algorithm SHA256 -LiteralPath '<path to the MSI>'`.
3. Open the MSI’s **Properties → Digital Signatures → Details**. Check that Windows reports a valid signature and that the signer matches the publisher named in the release notes. Stay online for certificate checks. Stop if the signature, digest, or publisher differs, or Windows warns you about the installer.
4. Run the verified MSI. Approve elevation only for the expected publisher. Open Abhracode, choose a disposable project folder, and confirm Restricted mode. Review changes before approving them. [Optional Gemini setup](GEMINI.md)

## Update or repair

Save work, resolve reviews, and stop jobs, terminals, and previews. If the installed release offers updates in **Settings → About**, read the release notes before confirming. For a manual upgrade, exit the app through **Window → Exit Abhracode** and verify the newer MSI as above. Use the supported upgrade path and keep the previous installation in place.

After installation, reopen Abhracode and verify the version, project, and permission mode. If servicing fails, let Windows finish rollback or restart. Use an approved current installer for recovery. Keep logs private and contact [Support](SUPPORT.md) before forcing another installation.

## Uninstall

1. Back up your projects and recovery material. If you connected Gemini, [disconnect and revoke](GEMINI.md) and arrange any hosted deletion before discarding your installation key.
2. Exit Abhracode completely, including the tray. Open **Windows Settings → Apps → Installed apps → Abhracode → Uninstall** and follow Windows prompts.
3. Keep your project folders, shared prerequisites, and any local records needed for recovery. Uninstalling leaves some settings and history and cannot remove Google grants or hosted records. For remaining data, follow the privacy notice for your release or contact [Support](SUPPORT.md).
