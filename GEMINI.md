# Connect Gemini to an Abhracode project

Managed enrollment is closed. Eligible personal Google accounts can use Independent with an authorized Tailscale network. Set up a custom app in Gemini on the web. If **Custom apps** is missing, check your account eligibility. [Google’s Custom Apps guide](https://support.google.com/gemini/answer/17209137?hl=en)

## Independent — Use your own Tailscale connection

1. Choose an ordinary project in Restricted mode. In **Settings → Connection**, select **Independent — Use your own Tailscale connection**. Review the native confirmation that the address is public. Use an authorized Tailscale network with Funnel, MagicDNS and HTTPS enabled. An existing service on port 443 must be preserved. Tailscale is separate from Setup and has its own terms and limits.
2. If prompted, choose **Get Tailscale**, install the Windows app, sign in to your existing permitted network and return to Abhracode. Use **Open Tailscale setup** if presented and obtain any required administrator approval. Select **Check Connection** and wait for the ready address.
3. Select **Copy URL**, then **Open Gemini** and go to **Settings → Connected Apps → Custom apps**, add a custom app and paste the URL. Leave the advanced OAuth fields blank. Check that the consent page uses the HTTPS hostname shown in Abhracode and displays your chosen project. Select **Copy consent code** only when the matching consent page asks for it. Keep the code private and verify access with a harmless read.
4. Return to **Settings → Connection**. If **Enable persistent Gemini renewal** appears, it applies to already-authorized confidential registrations. Review the local confirmation carefully. The long hexadecimal aliases identify grants but do not identify a Google account. Confirm only if you recognize every registration shown from your own linking activity. Cancel and seek private support if you cannot establish that. Abhracode will continue using the existing renewal policy if you cancel.
5. Approval keeps the current refresh credential and existing session, while Gemini must still authenticate with its registered client secret on renewal. Access expires after one hour, and the confidential refresh idle window is 90 days from the last successful issuance. Approvals do not bypass Restricted mode or local action reviews. Public clients are ineligible and continue rotating credentials. Never paste a refresh token or client secret into Abhracode or share one with support.
6. Leave the app linked. After an hour, try another harmless read, and repeat after a restart. If Gemini asks to connect again, check the existing connection and try a harmless read before relinking. A credential Gemini has already lost cannot be recovered by enabling persistent renewal. If a fresh link is necessary, approve the new registration only after verifying it.

Independent uses a public Tailscale address instead of the Managed gateway. Google receives the authorized project content and tool results. If Tailscale is temporarily unavailable, leave the connection saved and use **Check Connection** or **Reconnect**. If the hostname changes, disconnect and link the new URL. **Disconnect** or switching to Managed revokes Independent access. Remove obsolete custom apps in Gemini. Do not downgrade after enabling persistent renewal without a recovery plan.

## Manage access

Independent supports one project at a time. Disconnect it before selecting a different project. For another Google account, sign in to that account in Gemini and add the custom app independently.

For one Google account, disconnect its custom app in Gemini. To withdraw all Managed Gemini access for the current project on this PC, use **Settings → Connection → Disconnect this project** in Abhracode. For Independent choose **Disconnect** in its connection panel. Remove any old entries in Gemini. Review Google History separately.

If Gemini asks for authorization again, check your existing link and connection details before relinking.

## Recover a lost Managed device

Existing Managed testers can keep their recovery code from **Consent secret → Recovery code** privately away from the PC. When the gateway is reachable, follow the recovery flow below. On a trusted PC, open **Settings → Connection → Advanced → Revoke a device using a recovery code**. Verify the device suffix before confirming. If the result is uncertain, retry using the same code. Also unlink affected apps in Gemini and secure the Google account.

Revocation stops future access. It cannot remove files on the lost PC, erase Gemini History or undo previous actions. If the code is missing, unlink the apps in Gemini and seek [private support](SUPPORT.md). A replacement PC needs its own connection and consent. For a lost Independent device, also remove its custom app in Gemini and revoke the lost device from your Tailscale network using its administrator controls.
