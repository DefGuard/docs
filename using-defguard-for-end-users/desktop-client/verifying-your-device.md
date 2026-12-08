# Verifying your device (alpha)

{% hint style="warning" %}
Device verification is part of the Defguard 2.3 alpha. You need Desktop Client 2.3 and an administrator who has an Enterprise license.
{% endhint %}

Your administrator can ask you to verify a device. Verification confirms that the device belongs to you. You and the administrator compare a 6-digit code.

For how administrators use this feature, see [Device attestation and verification](../../features/device-attestation-and-verification.md).

## Show your verification code

1. Contact your administrator, for example on a call or in a chat. They start the verification on their side.
2. In the Defguard desktop client, select your instance.
3. Click **Instance settings** and then **Verify**.

<figure><img src="../../.gitbook/assets/device-verification-client-menu.png" alt="Instance settings menu with the Verify item highlighted"><figcaption><p>Open Instance settings, then Verify</p></figcaption></figure>

4. The client shows a 6-digit code. Read the code to your administrator, or click **Copy code to clipboard** and send it to them. The code changes every 60 seconds. **Code refreshes in** shows how much time is left.

<figure><img src="../../.gitbook/assets/device-verification-client-code.png" alt="Device verification screen with the 6-digit code highlighted"><figcaption><p>Read this code to your administrator</p></figcaption></figure>

5. Keep the screen open until the administrator decides.

When the administrator confirms the code, the screen closes. The client shows a **Verified** badge next to the instance name (1) and the message **Device successfully verified** (2).

<figure><img src="../../.gitbook/assets/device-verification-client-verified.png" alt="Desktop client with the Verified badge and the Device successfully verified message highlighted"><figcaption><p>Your device is verified</p></figcaption></figure>

{% hint style="info" %}
The **Verify** item shows only when your administrator uses this feature, and only while the device is not verified or blocked.
{% endhint %}

## If your device is blocked

If the administrator blocks the device, the client shows a **Blocked** badge (1), and the **Connect VPN** buttons are disabled (2). You cannot connect to any location of the instance.

<figure><img src="../../.gitbook/assets/device-verification-client-blocked.png" alt="Desktop client with the Blocked badge and a disabled Connect VPN button highlighted"><figcaption><p>A blocked device cannot connect</p></figcaption></figure>

Contact your administrator. Only they can enable the device again.

## Troubleshooting and common messages

| Message                                                                                | What to do                                                                                                                                                                                         |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verification session expired.                                                          | The session lasts 1 hour. Click **Restart verification**, or ask your administrator to start again.                                                                                                |
| Verification stopped                                                                   | Your administrator stopped the verification. Close the window.                                                                                                                                     |
| Could not reach the server. Check your connection and try again.                       | Check your internet connection.                                                                                                                                                                    |
| Device verification requires an enterprise license.                                    | Your Defguard instance has no Enterprise license. Tell your administrator.                                                                                                                         |
| This device is no longer registered with this instance. Add the instance again.        | The device was removed in Defguard. Get a new enrollment token, as in [Enrollment & Onboarding](../enrollment/), and [add the instance again](instance-configuration.md#manually-adding-instance). |
| Your account is inactive. Contact your administrator.                                  | Your account was disabled. Contact your administrator.                                                                                                                                             |
| The server uses a verification method this client does not support. Update the client. | Update the Defguard desktop client.                                                                                                                                                                |
