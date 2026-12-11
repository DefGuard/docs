# Device attestation and verification (alpha)

{% hint style="danger" %}
**Alpha feature**

Device attestation and device verification are part of the Defguard 2.3 alpha pre-release. They can change before the stable release. Test them on a non-production instance first. To get the alpha builds, see [Pre-production and development releases](../deployment-strategies/pre-production-and-development-releases.md).
{% endhint %}

{% hint style="warning" %}
**Availability**

This feature requires an Enterprise plan. See the [pricing page](https://defguard.net/pricing/) for details. Without an Enterprise license, Defguard hides the attestation and verification columns, filters and actions.
{% endhint %}

Defguard 2.3 adds two ways to trust a device, not only its user:

* **Device attestation** proves that the device has real security hardware. When a user adds a Defguard instance in the desktop client, the client creates a key inside the device's TPM 2.0 chip (Windows and Linux) or uses Apple App Attest (macOS). Defguard checks the hardware evidence and records the result for the device.
* **Device verification** proves that the device belongs to the user. An administrator and the user compare a 6-digit code that the desktop client shows. If the codes match, the administrator marks the device as verified. If something is wrong, the administrator blocks the device.

This page explains both features step by step for administrators. For the user side, send your users to [Verifying your device](../using-defguard-for-end-users/desktop-client/verifying-your-device.md).

## Attestation during enrollment

The desktop client attempts attestation automatically when a user enrolls a new device. If attestation succeeds, Defguard registers the device's identity key and marks the device as **Attested**.

1. The user adds the instance in the desktop client with an enrollment token.
2. The client registers the device's WireGuard key with Defguard.
3. The client creates a hardware-protected identity key: in the TPM on Windows and Linux, or with Apple App Attest on macOS.
4. Defguard sends a one-time challenge. The challenge is bound to the enrollment token, the device and its WireGuard key.
5. The client answers with evidence from the hardware.
6. Defguard checks the evidence and sets the **Attestation** status of the device.

For a TPM, Defguard checks that the identity key is inside the same TPM as the Endorsement Key (EK). Then it checks that the EK certificate comes from a TPM manufacturer that Defguard trusts. For Apple App Attest, Defguard checks that Apple signed the evidence for the official Defguard app.

This enrollment check is separate from the proof of possession required when connecting to a location that enforces attestation. At connection time, the client answers a fresh challenge to prove it can still use the registered key. It does not repeat enrollment attestation. See [Attestation in posture\
checks](device-attestation-and-verification.md#step-5-attestation-in-posture-checks).



## Requirements

| Component                              | Requirement                                                                                                                                                       |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Defguard Core, Edge and desktop client | 2.3 alpha. All three must be updated.                                                                                                                             |
| License                                | Enterprise                                                                                                                                                        |
| Windows                                | TPM 2.0.                                                                                                                                                          |
| Linux                                  | TPM 2.0 at `/dev/tpmrm0`. The owner and endorsement authorizations must be empty. The client package installs the required `tpm2-tss` libraries.                  |
| macOS                                  | macOS 27 or newer. Startup security set to **Full Security**. The official, signed Defguard app. The Mac must be able to reach Apple's servers during enrollment. |
| iOS and Android                        | Not supported in this alpha.                                                                                                                                      |

TPM key types: Defguard accepts an RSA 2048 or ECC P-256 Endorsement Key.

## Step 1: Check the trusted TPM manufacturers (optional)

Defguard has a built-in list of certificate authorities (CAs) from TPM manufacturers. It uses this list to check the EK certificate of each TPM. The list includes CAs from AMD, Atmel, Google, Infineon, Intel, Microsoft, NSING, Nationz, Nuvoton, Qualcomm and STMicroelectronics. Apple's App Attest root CA is also built in, but it is not shown in the list.

To see the list:

1. In the left menu, click **Settings**.
2. On the **General** tab, click **Device Attestation**.

<figure><img src="../.gitbook/assets/device-attestation-settings-card.png" alt="Settings page, General tab, with the Device Attestation card highlighted"><figcaption><p>Open Settings, then Device Attestation</p></figcaption></figure>

3. To find a CA, type a name, vendor, serial number or SHA-256 fingerprint in **Search**.
4. To download a CA certificate as a `.pem` file, click the download icon in its row.

<figure><img src="../.gitbook/assets/device-attestation-ca-list.png" alt="Device Attestation page with the search field and a download icon highlighted"><figcaption><p>Search the CA list and download a certificate</p></figcaption></figure>

The list is read-only. In this alpha, you cannot add your own CA. If the TPM manufacturer of a device is not in the list, the device gets the status **Unrecognized**.

## Step 2: Enroll devices with the desktop client

The desktop client tries attempts an attestation automatically every time a user enrolls a new device, no manual action is required.

1. Give the user an enrollment token. See [Remote user enrollment](remote-user-enrollment/) and [Desktop client auto-provisioning](desktop-client-auto-provisioning/).
2. The user adds the instance in the desktop client, as in [Instance configuration](../using-defguard-for-end-users/desktop-client/instance-configuration.md).

While the client attests the device, the **Add Instance** button shows a spinner. This can take up to 2 minutes.

{% hint style="info" %}
Attestation runs only when a device is enrolled for the first time from the desktop app.
{% endhint %}

The challenge is valid only while the enrollment session is active. You set this time in **Enrollment** → **General** → **Enrollment session expires in**.

## Step 3: Check the attestation status

1. In the left menu, under **Identity & Access**, click **User Devices**.
2. Look at the **Attestation** column.
3. The **Verification** column shows if the device is verified. See [Step 4](device-attestation-and-verification.md#step-4-verify-device-ownership).

<figure><img src="../.gitbook/assets/device-attestation-user-devices.png" alt="User Devices table with the Attestation and Verification columns highlighted"><figcaption><p>Attestation and Verification columns on the User Devices page</p></figcaption></figure>

The status can be one of these values:

| Status                | Meaning                                                                                                                                                                                      |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Attested**          | The hardware evidence is valid. For a TPM, the EK certificate chains to a trusted CA.                                                                                                        |
| **Unrecognized**      | The TPM evidence is valid, but the EK certificate does not chain to a CA in the [built-in list](device-attestation-and-verification.md#step-1-check-the-trusted-tpm-manufacturers-optional). |
| **Failed**            | The device sent evidence, but the evidence is not valid.                                                                                                                                     |
| **Not attested**      | The device has not completed attestation. This is the default for all devices. A TPM without an EK certificate also stays in this status.                                                    |
| **Attested manually** | Reserved for a later release. No action in this alpha sets this status.                                                                                                                      |

To show only devices with a specific status:

1. Click the filter icon in the **Attestation** column header.
2. Select one or more statuses and click **Submit**.

<figure><img src="../.gitbook/assets/device-attestation-filter.png" alt="Attestation column filter with the status options"><figcaption><p>Filter devices by attestation status</p></figcaption></figure>

To see the status of one device:

1. Click the device name.
2. In the **Device details** drawer, look at the **Attestation and Verification** section.

<figure><img src="../.gitbook/assets/device-attestation-device-details.png" alt="Device details drawer with the Attestation and Verification section highlighted"><figcaption><p>Attestation and verification status in the device details</p></figcaption></figure>

{% hint style="warning" %}
You cannot change the WireGuard key of an **Attested** device. The key is bound to the hardware identity. If the key of any device changes, Defguard resets its verification to **Unverified**.
{% endhint %}

## Step 4: Verify device ownership

Device verification works on any user device. It does not require attestation. You need the user to be available, for example on a call or in a chat.

### Verify with a code

1. On the **User Devices** page, click the **⋯** menu in the row of the device.
2. Click **Verification**.

<figure><img src="../.gitbook/assets/device-verification-admin-menu.png" alt="Device row menu with the Verification action highlighted"><figcaption><p>Start the verification from the device menu</p></figcaption></figure>

3. Defguard opens the **Verification** window with a 6-digit code. The code changes every 60 seconds. The device shows **Pending** in the **Verification** column while the session is open.

<figure><img src="../.gitbook/assets/device-verification-admin-modal.png" alt="Verification window with the code (3) and the Mark as verified button (5) highlighted"><figcaption><p>Your code (3) and the Mark as verified button (5)</p></figcaption></figure>

4. Ask the user to open **Instance settings** → **Verify** in their desktop client and to read their code to you. See [Verifying your device](../using-defguard-for-end-users/desktop-client/verifying-your-device.md).

<figure><img src="../.gitbook/assets/device-verification-client-code.png" alt="Desktop client Device verification screen with the 6-digit code highlighted"><figcaption><p>The code the user sees in the desktop client</p></figcaption></figure>

5. Compare the user's code with the code in your window (3).
   * If the codes match, click **Mark as verified** (5).
   * If you do not want to decide now, open **Actions** and click **Leave as unverified**.
   * If you do not trust the device, open **Actions** and click **Block device**.

The desktop client gets your decision at once. For a verified device, the client shows a **Verified** badge next to the instance name (1) and the message **Device successfully verified** (2).

<figure><img src="../.gitbook/assets/device-verification-client-verified.png" alt="Desktop client with the Verified badge and the success message highlighted"><figcaption><p>The desktop client after the administrator marks the device as verified</p></figcaption></figure>

A verification session stays open for 1 hour. If you close the window, Defguard cancels the session.

### Other verification actions

You find these actions in the **⋯** menu of a device row, in the **Actions** menu of the **Device details** drawer, and in **Bulk actions** when you select more than one device.

| Action                  | What it does                                                                                                    |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Mark as verified**    | Sets the device to **Verified** without a code check. Use it only when you trust the device for another reason. |
| **Revoke verification** | Sets a verified device back to **Unverified**.                                                                  |
| **Block**               | Blocks the device. It immediately loses access to all locations of the instance.                                |
| **Enable**              | Removes the block.                                                                                              |

### What a block does

A blocked device cannot connect to any location. The desktop client shows a **Blocked** badge (1) and disables the **Connect VPN** buttons (2).

<figure><img src="../.gitbook/assets/device-verification-client-blocked.png" alt="Desktop client with the Blocked badge and a disabled Connect VPN button highlighted"><figcaption><p>A blocked device in the desktop client</p></figcaption></figure>

## Step 5: Attestation in posture checks

When you [create or edit a posture check](device-posture-verification.md), use the **Device attestation** step to set the requirements for that policy. Assign the policy to the VPN locations where you want to enforce it.

* **Desktop Device Attestation** (2): require both an **Attested** status and fresh proof that the client can still use the key registered during enrollment.
* **Manual device verification** (3): also require a verified device. This option appears after you turn on attestation.
* **Mobile Device Attestation**: the same for mobile devices. Mobile clients do not support attestation in this alpha release.

<figure><img src="../.gitbook/assets/device-attestation-posture-step.png" alt="Add posture check wizard, Device attestation step, with the attestation toggle highlighted"><figcaption><p>Device attestation step of the posture check wizard</p></figcaption></figure>

#### What happens when a user connects to attestation-protected location

* **Without MFA:** Core verifies the device proof before authorizing the VPN session and returning the WireGuard preshared key.
* **With MFA:** Core verifies the device proof before starting the first MFA step. The VPN connects only after the user completes all required MFA steps.

## Activity log

Verification actions are recorded in the [activity log](activity-log/). Attestation results are not recorded in this alpha.

| Event                         | When                                                                     |
| ----------------------------- | ------------------------------------------------------------------------ |
| Device verification started   | An administrator opened a new verification session.                      |
| Device verification cancelled | An administrator closed the session, or clicked **Leave as unverified**. |
| Device verified               | A device was marked as verified.                                         |
| Device verification revoked   | The verification of a device was revoked.                                |
| Device blocked                | A device was blocked.                                                    |
| Device enabled                | A blocked device was enabled.                                            |

## Troubleshooting

### A device shows "Not attested"

Possible causes:

* The device has no TPM 2.0, or the TPM is turned off in the firmware.
* The device was enrolled with a client older than 2.3, with the `dg` command-line client, or by adding an instance that was already saved in the client.
* The TPM has no EK certificate.
* On Linux, the TPM owner or endorsement authorization is set, for example with `tpm2_changeauth`.
* On macOS, the Mac runs an older macOS than 27.

To see why the client skipped attestation, set the client log level to **Debug** in **Settings** → **Logging threshold**, restart the client and enroll again. Look for these lines in the client log:

* `Attested device <id> for local instance <id>`: attestation passed.
* `Identity preparation skipped for device <id>, local instance <id>: <reason>`: the client could not use the hardware. The reason is, for example, `Unavailable` (no TPM) or `PermissionDenied`.
* `Attestation for device <id>, local instance <id>, failed at stage <stage>`: attestation started but did not finish.

On Windows and Linux, the TPM work runs in the Defguard background service. Its logs are in `/var/log/defguard-service/` on Linux and in `\Logs\defguard-service` on the system drive on Windows. See also [Sending support information](../support-1/sending-support-information/desktop-client.md).

### A device shows "Unrecognized"

The TPM works, but its manufacturer CA is not in the [built-in list](device-attestation-and-verification.md#step-1-check-the-trusted-tpm-manufacturers-optional). Send us the TPM manufacturer and model through [support](../support.md), so that we can add the CA.

### A device shows "Failed"

The evidence did not pass the check. On macOS, make sure that the Mac uses **Full Security** in Startup Security Utility and runs the official Defguard app, not a self-built copy.

### Attest a device again

The client does not retry attestation by itself. To try again:

1. On the **User Devices** page, delete the device.
2. In the desktop client, delete the instance: **Instance settings** → **Delete instance**.
3. Give the user a new enrollment token, as in [Remote user enrollment](remote-user-enrollment/), and enroll the device again.

You cannot attest an **Attested** device again.
