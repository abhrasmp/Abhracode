# Abhracode setup guide for Windows

[Abhracode home](README.md) · [Latest release](https://github.com/abhrasmp/Abhracode/releases/latest) · [Support](SUPPORT.md)

Use a disposable project with no private files. The walkthrough shows version 1.0.10. Check the release notes for the version you’re installing.

1. [Download and install](#1-download-and-install)
2. [Complete first launch](#2-complete-first-launch)
3. [Open a project in Restricted mode](#3-open-a-project-in-restricted-mode)
4. [Start Independent mode](#4-start-independent-mode)
5. [Add and verify the Gemini custom app](#5-add-and-verify-the-gemini-custom-app)
6. [Review local approvals](#6-review-local-approvals)
7. [Check for and install a verified update](#7-check-for-and-install-a-verified-update)

## Windows compatibility

- **Windows 11:** Use a supported release on a native Intel or AMD x64 PC.
- **Windows 10:** Setup’s version floor is build 17763 (1809). Use an edition that still receives security updates and supports the required runtimes. Microsoft lists .NET 11 support for specific Windows 10 LTSC and Enterprise releases. Check your exact edition and build before installing. [Microsoft .NET support matrix](https://learn.microsoft.com/en-us/dotnet/core/install/windows#supported-versions) · [WebView2 compatibility](https://learn.microsoft.com/en-us/microsoft-edge/webview2/#supported-windows-versions)
- **Architecture:** ARM64 (including x64 emulation), 32-bit Windows, and Windows Server are outside this beta’s requirements.
- **Prerequisites:** Have administrator approval, local disk space, and internet access. The 1.0.10 Setup can fetch the x64 .NET 11 Desktop Runtime, Microsoft Edge WebView2 Evergreen, and Git for Windows if they’re missing.

## 1. Download and install

1. Open the official [latest release](https://github.com/abhrasmp/Abhracode/releases/latest). In that release’s **Assets**, download **Abhracode-Setup.exe** and **SHA256SUMS.txt** to the same folder. Review the terms and privacy notice attached to that release. For an older installer, choose its Direct release from the [release history](https://github.com/abhrasmp/Abhracode/releases) and use the checksum list on that same page.
2. Open PowerShell in that folder and run the command below. Compare the entire `Hash` with the `Abhracode-Setup.exe` entry in `SHA256SUMS.txt`. Stop if they differ. For independently authenticated release approvals, follow the [Direct verification guide](DIRECT-VERIFY.md).

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\Abhracode-Setup.exe
   ```

3. Open the verified download and follow Setup. Provide administrator approval if you are authorized to install software on that PC. Keep the PC online so Setup can fetch missing .NET, WebView2, or Git prerequisites.
4. When Setup finishes, open **Abhracode** from the Windows Start menu.

> **Windows may show Unknown publisher.** This Setup has no Authenticode publisher signature. A matching checksum checks file integrity against the release listing. Keep SmartScreen, Smart App Control, antivirus, and organization policy in effect. If Setup is blocked, stop and [contact support](SUPPORT.md).

![Official GitHub release assets with callouts for Abhracode-Setup.exe and SHA256SUMS.txt](assets/setup/release-assets.webp)

*① Download Setup. ② Download the checksum list from the same release. The screenshot shows [version 1.0.10](https://github.com/abhrasmp/Abhracode/releases/tag/v1.0.10-direct).*

## 2. Complete first launch

1. Before choosing a folder, create a disposable project such as `Abhracode-Docs-Demo-1010`. Create a file named `field-notes.md` in it containing `Demo marker: ORCHARD-17`. Keep this folder separate from your work and personal files.
2. On **Welcome**, select **Get started**. Select **Choose project folder → Browse computer…**, select the disposable folder, and then select **Continue**. Abhracode opens it in **Restricted** mode.
3. On **Connect Gemini**, select **Continue with local work**. On **Ready to start**, select **Finish setup**. You can connect Gemini later from **Settings → Connection**. Managed is temporarily unavailable.

![Abhracode first launch with Get started highlighted](assets/setup/welcome.webp)

*① Starts the first-launch guide. You’ll choose the project before connecting a provider.*

![Ready to start screen showing the demo project ready for local work and Finish setup highlighted](assets/setup/finish-setup.webp)

*① Finish setup to open Home.*

## 3. Open a project in Restricted mode

1. From onboarding, select the folder as described above. After onboarding, use the project selector at the top right or the **Projects** page to open a different folder.
2. On **Home**, confirm the project name and check that **Permission mode** shows **Restricted**. Keep it on for the walkthrough. Restricted mode asks for approval before sensitive operations. Approved processes can still reach files outside the project and use the network with your Windows permissions.
3. Select **Browse files**, then open `field-notes.md` in the read-only viewer. This works while Gemini is disconnected.

![Abhracode Home with Restricted marked in the Permission mode card and Browse files marked below](assets/setup/restricted-workspace.webp)

*① Confirm Restricted. ② Browse project files.*

![Read-only file viewer showing the two Markdown files in the disposable project](assets/setup/project-files.webp)

*Select a file from the list to inspect its contents.*

## 4. Start Independent mode

1. Confirm your Gemini account has **Custom apps** and your Tailscale network permits Funnel for this device. Funnel is available on all Tailscale plans, including Personal for eligible non-commercial use. Review the [account, plan, and network requirements](GEMINI.md#before-you-connect). If a requirement is unavailable, continue working locally.
2. With the disposable project open in Restricted mode, choose **Settings → Connection → Independent — Use your own Tailscale connection**. The beta still displays a Managed option, but **Managed is temporarily unavailable**.
3. Read the native confirmation. Funnel publishes a publicly reachable HTTPS address for this project. Only authorized clients can use the project through Abhracode. Continue only if your network administrator permits the exposure and you intend to connect this project.
4. If prompted, use **Get Tailscale** and sign in to your authorized network. Follow **Open Tailscale setup** if Abhracode displays it. Ask the network administrator about Funnel permissions or an existing service on port 443 before making any changes. Return to Abhracode, use **Check Connection** when available, and wait for the ready address.

![Settings Connection showing the Independent option highlighted](assets/setup/independent-mode.webp)

*① Opens the public-address confirmation shown below.*

![Abhracode’s native confirmation explaining that Tailscale Funnel publishes a reachable HTTPS address and that local approvals still apply](assets/setup/independent-disclosure.webp)

## 5. Add and verify the Gemini custom app

1. In Abhracode’s **Settings → Connection**, select **Copy URL**, then **Open Gemini**. Keep the URL private and paste it only into the intended custom app form.
2. In Gemini on the web, open **Settings → Connected Apps → Custom apps**. If **Connected Apps** is under **Personal Intelligence**, open that menu first. Choose **Add a custom app** or use the custom app link field if this is your first connection. [Google’s custom app instructions](https://support.google.com/gemini/answer/17209137?hl=en)
3. Paste the URL as the MCP server URL and leave the advanced OAuth fields blank. When prompted to authorize, check that the consent page uses the same HTTPS hostname shown in Abhracode and names the intended project. Use **Copy consent code** only when that matching page requests it. Keep the code out of chat, screenshots, and support messages.
4. Verify with a read-only request in Gemini. For example, ask “Use Abhracode to read `field-notes.md` and report the demo marker. Leave the file unchanged.” Check the returned value against the file you created. In **Settings → Connection**, look for confirmation that Gemini successfully used a tool in this project. Authorization alone means Gemini may attempt a tool call. A successful read verifies it.

See [Gemini connection troubleshooting](GEMINI.md#troubleshoot-independent-mode) or [manage access and disconnect](GEMINI.md#manage-access).

## 6. Review local approvals

1. When **Approval waiting** appears, select **Review request**. To see a local example without Gemini, open **Browse files → Output → New terminal…** and review the request without approving it.
2. Read the request title and project folder. Check **Exact operation details** for the executable, arguments, and scope. For a file edit, inspect the affected paths and diff. Check the timer and whether the action can be undone.
3. Use **Deny request** if anything is unexpected. Use **Decide later** to close the review while it is still pending. Approve only an action you intend to run and understand. This walkthrough denies the terminal request.
4. Check **Activity** for the outcome. If you see unexpected activity, use **Emergency pause** to interrupt supervised work, then inspect affected files. Use your backup if you need to recover completed changes.

![Restricted-mode terminal approval identifying the project, exact operation details, and decision buttons](assets/setup/local-approval.webp)

*① Inspect the exact operation. ② Deny an unfamiliar request. The demo terminal never starts.*

## 7. Check for and install a verified update

1. In an update-enabled Direct installation, open **Settings → About → Check for updates**. If you see **You’re up to date**, you’re done.
2. When Abhracode offers a newer version, review its version and release notes. Select **Download and verify** and save Setup to a private local folder. If the download is interrupted, check your connection and available space, then retry through the updater. Stop if verification fails or the approval has expired.
3. Select **Show verified installer**. Abhracode rechecks the current approvals and the saved installer before selecting it in Explorer. If you move the file or postpone installation, use **Show verified installer** again for a fresh check.
4. Back up your projects, finish reviews and jobs, and select **Window → Exit Abhracode** to quit fully, including the tray. Keep the existing Direct installation in place. Open the verified Setup from Explorer and follow normal Windows prompts. If Windows blocks it, stop. If servicing fails, let Windows Installer finish rollback before retrying or contacting support.
5. Reopen Abhracode. Confirm the new version under **Settings → About**, then check the active project, **Restricted** permissions, and history.

![Abhracode 1.0.10 About pane with Check for updates and the result You’re up to date](assets/setup/check-for-updates.webp)

*① Run a manual check. ② If you’re up to date, no installer is offered. The numbered steps above describe the flow when a newer release is available.*

## Troubleshooting

| What you see | What to check |
| --- | --- |
| Windows blocks Setup | Keep Windows protections enabled. Confirm the official release and the full installer hash, then contact support if the block persists. |
| Setup reports missing prerequisites | Confirm native x64 Windows, administrator approval, and internet access. If your organization manages prerequisites, ask its administrator. |
| **Custom apps** is missing | Check [Google’s current eligibility requirements](https://support.google.com/gemini/answer/17209137?hl=en). Continue locally if the feature is unavailable. |
| The Independent URL is unavailable | Check Tailscale sign-in and network permission for Funnel, MagicDNS, and HTTPS. Preserve any existing service on port 443. [Independent troubleshooting](GEMINI.md#troubleshoot-independent-mode) |
| Gemini appears authorized but can’t read the test file | Confirm the original project is open in Restricted mode and local work is resumed. Check the connection in Abhracode and try the harmless read again. |
| Update verification fails, expires, or the transfer is interrupted | Leave the installed version in place. Check again to fetch current approvals, then retry through the updater if it offers a release. If the issue persists, send the version and a redacted error to [support](SUPPORT.md). |

## Uninstall

1. If you connected Gemini, [disconnect and remove the custom app](GEMINI.md#manage-access) first. Keep any recovery material you still need somewhere private.
2. Quit through **Window → Exit Abhracode**. In Windows, open **Settings → Apps → Installed apps** (or **Apps & features** on Windows 10), select **Abhracode**, and choose **Uninstall**.
3. Your projects, some local records, and provider data may remain. See the [Privacy Notice](PRIVACY.md) for data and retention details.
