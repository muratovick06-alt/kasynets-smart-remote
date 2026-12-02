# Privacy and data handling

This description is based on inspection of the current private Android build
materials, including the 1.0.2 maintenance changes. It describes the application,
not the separate services operated by GitHub, a TV app or the user's browser.

## Data handled by the app

| Data | Purpose and handling |
| --- | --- |
| Discovered TV service name and address | Find and reconnect to the selected television; retained locally when selected. |
| TV certificate fingerprint | Recognize the paired TV on later connections; retained locally after acknowledged pairing. |
| Client private key | Generated and used through AndroidKeyStore; non-exportable through the reviewed key implementation. |
| Pairing code | Used for the current pairing exchange; not retained as a preference or included in app diagnostics. |
| Entered remote text | Sent to the selected TV's text-input service; not intentionally recorded in the app diagnostics. The TV app handles the received text. |
| Language preference | Retained locally to restore the chosen interface language. |
| Connection diagnostics | Retained locally to explain connection problems; may contain device/network information and exception details. |

The reviewed implementation has no advertising SDK, analytics SDK, mandatory
cloud backend, account or subscription flow. Remote commands do not require a
Kasynets server. The Android INTERNET permission is used for network sockets;
its name alone does not imply a cloud service.

## Permissions and backup

The manifest declares network, Wi-Fi state, Wi-Fi multicast and nearby Wi-Fi
permissions for connection and discovery. It does not declare camera,
microphone, contacts or location permissions. Nearby Wi-Fi is declared as not
used for location. Actual permission prompts depend on Android configuration.

The reviewed manifest disables app backup. Its data-extraction rules exclude
application data from cloud backup and device transfer. Device behavior and
operating-system protections still form part of the trust boundary.

## User controls and sharing

**Forget this TV** removes locally stored trust for that TV's saved identity.
This action does not claim to remove the phone's record from the TV's own
settings. Clear app storage through Android settings to remove application
preferences and diagnostic state; the operating system controls keystore
lifecycle and any remaining device-side records.

**Copy diagnostics** places the current summary on the clipboard. Review and
redact it before sharing. Do not publish private network addresses, pairing
codes, certificates, keys or credentials. Public GitHub discussions are not a
private support channel.

Opening the optional kasynets.com link launches a browser and initiates a
separate website visit. Third-party TV applications such as YouTube and Netflix
operate under their own privacy policies.

For questions, use the contact options at [kasynets.com](https://kasynets.com).
These notes describe the reviewed design; no independent privacy or security
certification is claimed.
