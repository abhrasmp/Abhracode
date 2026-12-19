# Abhracode security

Security reporting covers the Abhracode desktop beta, its official release distribution and Abhracode-operated services. Managed enrollment is closed. Report issues that are solely in a third-party product or service through that provider’s security channel.

## Report a vulnerability privately

Use GitHub’s private vulnerability form. If the form is unavailable, email abhrasmp@gmail.com. Include the affected Abhracode version, Windows build, a short account of the impact and the minimum redacted steps to verify the issue in an environment you control. Test with synthetic data and systems you own or have permission to test. Avoid production services, other users’ data and disruption. We never ask for credentials or unnecessary project data. Keep passwords, tokens, connection URLs, recovery codes, private keys, project contents and full logs out of the report. [Report privately](https://github.com/abhrasmp/Abhracode/security/advisories/new)

Please coordinate disclosure through the private report so an assessment and response can be prepared. You may report to competent authorities and exercise your rights under applicable law. The beta does not have a paid bounty or a guaranteed response or fix time.

## If you see unexpected activity

Use Emergency Pause, inspect Activity and affected files, and avoid retrying until you understand the result. Completed actions may require recovery from a separate backup. If a Gemini link may be compromised, disconnect the affected project in Abhracode when available and unlink the custom app in Gemini. For Independent mode, use your authorized Tailscale device controls if necessary. For a prior Managed test, contact support before discarding the installation key or recovery material. [Connection recovery](https://github.com/abhrasmp/Abhracode/blob/main/GEMINI.md)

## Verify releases and limit risk

Use the official Direct release. Setup is unsigned and Windows or organization policy may block it. Leave those protections enabled. The Direct updater verifies the release approvals and saved Setup before selecting the file in Explorer. Use separate backups, keep Restricted mode on for routine work, and review AI changes and commands before approval. [Release verification](https://github.com/abhrasmp/Abhracode/blob/main/DIRECT-VERIFY.md)
