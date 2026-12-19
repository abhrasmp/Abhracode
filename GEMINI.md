# Connect Gemini to Abhracode

[Abhracode home](README.md) · [Visual setup guide](INSTALL.md#4-start-independent-mode)

In 1.0.10, **Independent** connects Gemini to one project through your authorized Tailscale network. **Managed is temporarily unavailable.** You can use Abhracode locally without a Gemini connection.

## Before you connect

1. Check that **Custom apps** is available in your Gemini web account. Google currently requires a personal account, age 18 or older, U.S. location, English, and Gemini History enabled. Work and school accounts are ineligible for this feature. Review current availability and the implications of enabling History before deciding. [Google’s eligibility and setup guide](https://support.google.com/gemini/answer/17209137?hl=en)
2. Use a Tailscale plan that permits your use. Funnel is available on all plans, including the free Personal plan for non-commercial use. For work or commercial use, use a plan your organization authorizes for that use. [Tailscale plans](https://tailscale.com/pricing)
3. Use the supported Tailscale Windows client. Your Tailscale network needs MagicDNS and HTTPS enabled, and its access policy must permit Funnel for this device. Abhracode uses port 443. If an existing service uses that port, leave it in place and ask the network administrator. [Tailscale for Windows](https://tailscale.com/docs/install/windows) · [Funnel requirements](https://tailscale.com/docs/features/tailscale-funnel)
4. Open a disposable project in **Restricted** mode. Funnel makes the HTTPS address publicly reachable. Project use requires authorization. Selected project content and tool results can reach Google. Review the [Privacy Notice](PRIVACY.md) before linking.

Follow the visual guide to [start Independent mode](INSTALL.md#4-start-independent-mode) and [add the custom app and verify a read](INSTALL.md#5-add-and-verify-the-gemini-custom-app). Treat your connection URL and consent code as private.

## Troubleshoot Independent mode

- **No Custom apps section.** Check that you are in Gemini on the web and that the signed-in account qualifies. Use local work while the feature is unavailable. [Google’s Custom Apps guide](https://support.google.com/gemini/answer/17209137?hl=en)
- **No ready address.** Check that Tailscale is installed, signed in, and permitted to use Funnel. For a temporary outage, leave the connection saved and use **Check Connection** or **Reconnect**.
- **The hostname changed.** Disconnect in Abhracode. Remove the old custom app in Gemini, then link the new URL using the same verification steps.
- **Gemini asks you to reconnect.** Check the saved connection and try a harmless read before relinking. If you must link again, authorize only the intended project in the expected browser tab.

## Optional persistent renewal

1. After successfully linking, return to **Settings → Connection**. If **Enable persistent Gemini renewal** appears, it applies to already-authorized confidential registrations. Review the local confirmation. The long hexadecimal aliases identify grants. Confirm only if you can match every grant to your own linking activity. If you cannot, cancel to keep the existing renewal policy and [contact support privately](SUPPORT.md).
2. An approved confidential registration keeps its current refresh credential and session. Gemini still authenticates on renewal. Access expires after one hour, and the confidential refresh idle window is 90 days from the last successful issuance. Public clients continue to rotate credentials. Restricted mode and local reviews still apply. Keep tokens and client secrets out of Abhracode input, chats, and support messages.
3. Leave the app linked and try another read after an hour and again after restarting the app. If Gemini has already lost the refresh credential, complete a fresh link and verify it before approving renewal for the new registration. Arrange recovery before downgrading an installation with persistent renewal enabled.

## Manage access

1. To switch to a different project, choose **Disconnect** in the Abhracode Independent connection panel before linking the new project. To link from another eligible Google account, set up its custom app from that account separately.
2. To remove one Google account’s link, remove the custom app in that account's Gemini settings. To revoke Independent access from this PC, choose **Disconnect** in Abhracode and remove obsolete custom app entries in Gemini. Review Gemini History separately.
3. If an Independent device is lost, remove its custom app in Gemini and use your authorized Tailscale administrator controls to revoke the lost device. Check affected files and account activity.

### Recover a lost device from earlier Managed testing

Existing Managed testers can retain the recovery code from **Consent secret → Recovery code** somewhere private away from the PC. When the gateway is reachable, use a trusted PC and open **Settings → Connection → Advanced → Revoke a device using a recovery code**. Verify the device suffix before confirming. If the outcome is uncertain, retry with the same code. Also remove affected apps in Gemini and secure the Google account.

Revocation stops future access. Address local copies, past actions, and Gemini History separately. If the recovery code is unavailable, remove the custom apps in Gemini and [contact private support](SUPPORT.md). A replacement device requires its own connection and consent.
