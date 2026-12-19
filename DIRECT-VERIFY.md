# Independently verify an Abhracode Direct release

Use this optional procedure for independent proof of the installer and its approvals. See the [ordinary installation guide](INSTALL.md) for standard setup.

## Before downloading

- Use native x64 Windows and check the prerequisites in the release notes. Use the operating system’s normal security settings.
- Obtain the current version and minimum sequence, verifier and helper SHA-256 digests, and both public-key fingerprints through a previously authenticated channel controlled by the release owner. If the release uses delegated freshness, obtain those two public-key fingerprints too. Confirm the ordered key-set digest. If you can only obtain these from the download page, stop and contact support through an already trusted channel.
- Install x64 PowerShell 7.5 or newer from Microsoft if you need the offline verifier. Local policy must allow it to run under the ordinary user account.

## Verify and install

1. Download Abhracode-Setup.exe, SHA256SUMS.txt, release notes, notices, terms, and privacy notice from the exact approved [GitHub release](https://github.com/abhrasmp/Abhracode/releases). The permanent installer tag ends in `-direct`. Get the current `update`, `update.1.sig` and `update.2.sig` from the current approved release or renewal. With delegated freshness also get `authorization` and its two signatures. Put these files together in a new private local folder. Leave old downloads separate.
2. Obtain the approved verifier and helper. Before running the verifier, use PowerShell's `Get-FileHash -Algorithm SHA256 -LiteralPath .\Verify-DirectRelease.ps1` and compare its digest with the independently authenticated one. Put `UpdateTrust.ps1` next to it. The verifier checks the helper’s independently supplied digest before loading it.
3. Run the verifier with the values from the authenticated release owner, using a normal PowerShell session. The two key arguments point to the ordered DER public-key files. Add `-FirstFreshnessKey` and `-SecondFreshnessKey` only when the approved key set includes those roles.

```powershell
./Verify-DirectRelease.ps1 -Bundle $downloadFolder -FirstPublicKey $keyOne -SecondPublicKey $keyTwo `
  -TrustedKeySetSha256 $approvedKeySet -TrustedToolsSha256 $approvedHelperHash `
  -MinimumVersion $approvedVersion -MinimumSequence $approvedSequence
```

4. The verifier reports the exact approved filename, SHA-256, version, sequence and expiry. Stop if any check fails. Keep the verified file in your private folder, check its digest again immediately before opening it, and install only with current approvals. Use normal Windows Installer interaction. Windows may display an unknown publisher because the independent signatures do not establish an Authenticode publisher. If Windows, SmartScreen, Smart App Control, your organization, or antivirus blocks the package, stop. Keep all protections enabled.
5. Open Abhracode normally. Confirm the version and Restricted mode and start with a disposable folder. Connect Gemini only if your release offers it and your account is eligible. Read the release privacy notice and connection disclosure first.

GitHub immutability helps preserve published assets. The first verification still depends on independently authenticating the release owner, both public-key fingerprints, and the verifier digest. A matching checksum supplied by the same download page cannot establish that trust.
