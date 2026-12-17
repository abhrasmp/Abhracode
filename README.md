<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="The Abhracode copper and porcelain mark on a graphite tile">
</picture>

# Abhracode

**Bring Gemini into your Windows development workflow.**

Connect Gemini to your local projects. Inspect code, review changes, run commands and build software with permissions you control.

Free to use, with no Abhracode account, subscription, or ads.

[Explore the workspace](#a-workspace-for-review) · [Get started](#get-started) · [Privacy and security](#privacy-and-security) · [FAQ](#faq) · [Support](SUPPORT.md)

> **Pre-release for Windows x64.** The public installer and managed Gemini enrollment are currently unavailable. Gemini setup will depend on release support and Google account eligibility.

## A workspace for review

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/activity-dark.webp">
  <source media="(max-width: 600px)" srcset="assets/activity-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/workspace-dark.webp">
  <img src="assets/workspace-light.webp" alt="Abhracode sample project showing completed booking form edits, passing checks, and browser verification">
</picture>

*The app shows sample project data and a simulated Gemini connection. The edits, checks, and browser result are part of the demonstration.*

Open the full workspace screenshot in [light mode](assets/workspace-light.webp) or [dark mode](assets/workspace-dark.webp).

- **Gemini.** Connect your own eligible Google account to a project when the release supports it.
- **Projects.** Open local folders and inspect files without a Gemini account.
- **Terminal.** Run local commands and inspect their output from the project workspace.
- **Change review.** Inspect affected files, proposed diffs, and command arguments before deciding.
- **Recovery.** Check saved results and available Git checkpoints before retrying or restoring work.
- **Permissions.** Use Restricted mode for sensitive actions and Emergency Pause when you need to interrupt work.

### Before a command runs

Review the command, working folder, and possible effects before deciding.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/review-dark.webp">
    <img src="assets/review-light.webp" width="560" alt="Sample command review with the proposed command, dependency changes, and approval choices">
  </picture>
</p>

*Sample request awaiting approval.* Open it at full size in [light mode](assets/review-light.webp) or [dark mode](assets/review-dark.webp).

## Get started

1. **Get the signed Windows MSI.** When a stable release is available, check the supported Windows version and prerequisites, verify the checksum, and confirm the publisher in Windows. [Installation guide](INSTALL.md)
2. **Open a folder in Restricted mode.** Start with a disposable project. Inspect a file and read any review prompt before approving an action.
3. **Connect Gemini if your release supports it.** In Abhracode, open **Local engineering → Connect Gemini**. Follow the connection card in your own eligible Gemini account. Confirm the selected project and keep your device recovery code private. [Connection and recovery guide](GEMINI.md)

## Privacy and security

**Local work.** Abhracode stores project settings, history, and recovery records on the PC. It sends no product telemetry. Logs and checkpoints can still contain sensitive information. Keep them private.

**Optional connected work.** The gateway processes connection information, requests, and results over encrypted connections. Selected project content and command output can reach Google. Review Gemini’s History settings and the privacy notice supplied with the release before you connect.

**Windows permissions.** Restricted mode gives you a chance to approve sensitive actions. Approved commands can reach files outside the selected folder and use the network with your Windows permissions. Use a project you trust and keep backups.

## FAQ

<details>
<summary>When can I download Abhracode?</summary>

The public installer is pending. The official distribution channel is [GitHub Releases](https://github.com/abhrasmp/Abhracode/releases). Published versions will list the supported Windows builds, prerequisites, verified publisher, and included features.

</details>

<details>
<summary>Do I need Gemini or an Abhracode account?</summary>

Local inspection works without Gemini. Abhracode has no customer accounts. The optional Gemini connection depends on the release and your Google account eligibility.

</details>

<details>
<summary>What happens if I uninstall or lose my PC?</summary>

Uninstalling removes the app. Projects, some local records, Google grants, and hosted records may remain. If you connected Gemini, unlink the app in Google and use your saved device recovery code to revoke a lost installation. [Disconnect and recover](GEMINI.md) · [Uninstall guide](INSTALL.md)

</details>

## Support

Use [GitHub Issues](https://github.com/abhrasmp/Abhracode/issues) for ordinary bugs. Email [abhrasmp@gmail.com](mailto:abhrasmp@gmail.com) for private support, privacy requests, and grievances. Use GitHub’s private reporting form for vulnerabilities. [Support guide](SUPPORT.md) · [Security policy](SECURITY.md)

---

**Abhracode** · Developed by **Abhra**, an independent developer in India.

[Support](SUPPORT.md) · [Security](SECURITY.md) · [GitHub Releases](https://github.com/abhrasmp/Abhracode/releases)

For release notifications, sign in to GitHub and select **Watch → Custom → Releases** on this repository.
