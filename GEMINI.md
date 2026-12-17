# Connect Gemini to a project

[← Abhracode home](README.md)

> **Pre-release.** Managed Gemini enrollment is currently unavailable. Follow these steps when a public release offers the connection.

## Before you connect

Start with a project you control and can safely share. Use your own eligible Google account. Check for **Connected Apps → Custom apps** in Gemini web. Availability depends on Google’s account, location, age, language, and History requirements. If the option is missing, continue locally. [Google’s Custom Apps guidance](https://support.google.com/gemini/answer/17209137)

The managed gateway processes connection credentials, requests, and results in readable form over encrypted connections. Selected file content and command output may reach Google. Review the privacy notice for your release and your Gemini History settings.

## Connect and verify

1. Open a disposable folder in Restricted mode and choose **Local engineering → Connect Gemini**. Review the disclosure and confirm enrollment. Store the device recovery code in a private password manager away from this PC.
2. Add the exact connection card URL as a custom app in Gemini web. Leave advanced settings blank. Confirm the HTTPS host, installation, and project match the card. Enter the local client secret only on the matching consent page. Keep it out of chat.
3. Ask Gemini to read a harmless file whose contents you know. Check the result and review each proposed write or command. Keep Restricted mode on for setup.
4. When changing folders, authorize the new project separately. Stop and seek support if an old connection can access the new project. If consent was cancelled or the connection failed, reopen the card on the same installation. For capacity limits, wait and retry later.

## Disconnect or recover a lost device

- **Unlink Google access.** Remove the connected app from each affected Gemini account. Review Google History separately.
- **Revoke a lost device.** Secure your Google account first. On a trusted copy, open **Local engineering → Revoke a Gemini device**, enter the saved code, and verify the displayed device suffix before confirming. Wait for verified confirmation. Retry with the same code if the outcome is uncertain.
- **Request deletion.** Revocation stops future access. It cannot wipe a lost PC or undo earlier actions. If the code is missing, or you need gateway data deleted, [contact support privately](SUPPORT.md). Keep any remaining installation key until the request has been resolved.
