# Install Abhracode on Windows

[← Abhracode home](README.md)

The beta targets native x64 Windows. Setup can fetch the .NET 11 Desktop Runtime, Microsoft Edge WebView2 Evergreen and Git for Windows when they are missing.

## Download and install

1. Open the official [Abhracode Releases](https://github.com/abhrasmp/Abhracode/releases) page. Review the [Terms](TERMS.md) and [Privacy Notice](PRIVACY.md). Choose the Direct release with a version tag ending in -direct and download **Abhracode-Setup.exe**. Tags that begin with update- carry update metadata.
2. Check the Setup SHA-256 against SHA256SUMS.txt from the release. For stronger verification, see [Verify a Direct release](DIRECT-VERIFY.md).
3. Open Setup and follow Windows prompts. Setup is unsigned and Windows may show **Unknown publisher**. Stop if Windows or organization policy blocks it. Leave Windows security protections enabled.
4. Open Abhracode from Start. Choose a folder you trust and begin in **Restricted** mode.

## Update

Open **Settings → About → Check for updates**, review the offer and select **Download and verify**. Save Setup to a private folder. Select **Show verified installer** to recheck current approvals and saved bytes, then locate the file in Explorer.

Back up your projects, finish jobs and reviews, and quit through **Window → Exit Abhracode**, including the tray. Open the verified Setup and follow the prompts. Keep your existing Direct installation in place. Reopen Abhracode afterward and confirm the version, project, Restricted mode and history. If Setup fails, allow Windows Installer to finish rollback before seeking [support](SUPPORT.md).

## Uninstall

Exit Abhracode. In **Windows Settings → Apps → Installed apps**, find **Abhracode** and select **Uninstall**. Follow the [Gemini access guide](GEMINI.md) if you connected an account. Projects, some local records, and hosted provider data can remain.
