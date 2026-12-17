# Defguard and post-quantum safety: where we stand

Two developments keep coming up in security conversations: quantum computing, and the use of AI to find new ways of breaking encryption. Users are unsure what they mean for their VPN. Here is a short, plain answer.

## The threat is real but not yet practical

Like almost all secure communication on the internet today, WireGuard, the VPN protocol Defguard is built on, relies on a type of encryption called elliptic-curve cryptography. It could be broken in two ways in the future:

* Quantum computers. A large enough quantum computer could break it. No computer that can do this exists today, and none is publicly known to be close.
* Mathematical breakthroughs. Researchers, increasingly helped by AI, keep looking for weaknesses in the math behind encryption. A breakthrough could break elliptic-curve cryptography without a quantum computer. No such weakness is known today.

Both threats are theoretical for now. They matter today because someone could record encrypted traffic now and keep it until they can decrypt it, years from now. This is called "harvest now, decrypt later".

## What protects Defguard users today

WireGuard has a built-in safeguard: an optional preshared key, an extra secret that both ends of a connection share. It relies on a different kind of cryptography that neither a quantum computer nor a break of elliptic-curve cryptography would affect. Connections that use one stay protected as long as the preshared is not leaked.

In the current Defguard release (2.2):

* Locations with [multi-factor authentication](../features/wireguard/multi-factor-authentication-mfa-2fa/) or [device posture checks](../features/device-posture-verification.md) get a fresh preshared key for every session. Today these keys are delivered over standard encrypted connections. That makes them an extra layer of protection, not yet a complete one.
* [Network devices](../features/network-devices/) that an administrator configures manually, without the enrollment process, can be given a preshared key. These connections are protected today as long as the key stays secret.

## What we are working on currently

In the short term, in order to provide full post-quantum safety as soon as possible, the first round of improvements focuses on making preshared keys fully protected:

* Delivering preshared keys only over connections secured with post-quantum encryption, based on the new NIST ML-KEM standard. It's combined with today's encryption, so an attacker would have to break both.
* Hardening how preshared keys are generated, stored and verified.
* Allowing preshared keys on [devices that connect with a standard WireGuard app](../using-defguard-for-end-users/adding-wireguard-devices/configuring-a-device-for-a-new-vpn-location.md).
* Providing guidance for administrators on what they can do today.

Our strategy and roadmap are public at [https://github.com/DefGuard/defguard/issues/4176](https://github.com/DefGuard/defguard/issues/4176), and we will update it as the work progresses.

## Looking further ahead

We are also evaluating other potential improvements to further improve our PQC resilience:

* Preshared keys for locations that don't use multi-factor authentication or device posture checks.
* Rotating preshared keys within a single session.
* Having the device and the VPN gateway agree on each preshared key directly using a post-quantum key exchange, so the key never travels over any network connection.

A connection without a preshared key relies on WireGuard's own protection until WireGuard itself adopts post-quantum encryption. We follow that work closely.
