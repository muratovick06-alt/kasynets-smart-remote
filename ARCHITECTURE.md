# Technical architecture

KASYNETS SMART REMOTE is a native Android application by **Kenan Muratović**
for **Kasynets AI Solutions**. These notes describe the latest reviewed private
implementation, including the subsequent 1.0.2 pairing fix. The public showcase
retains the 1.0.1 presentation label. Application code remains private.

## Components and responsibilities

| Component | Responsibility |
| --- | --- |
| Native Android UI | Remote, Numbers and Media views; device selection, pairing, language selection and connection feedback. |
| Session coordinator | Serialize connection operations, manage foreground reconnection and stop stale sessions. |
| Discovery | Use Android NSD with DNS-SD/mDNS to resolve compatible Android TV remote services; accept a manually supplied address. |
| Protocol transport | Perform the Remote V2 pairing and command exchanges over mutual TLS. |
| Secure client identity | Generate and use the non-exportable RSA client key in AndroidKeyStore. |
| Local state | Store the selected service, address, language, acknowledged TV fingerprint and local diagnostic summary in private preferences. |
| Television service | Display the pairing code, acknowledge the pairing exchange and expose supported remote capabilities. |

## Connection and trust lifecycle

1. The user discovers a TV or supplies its network address.
2. During explicit pairing, the app establishes a TLS connection to the TV's
   pairing service. Android TV uses a self-signed device certificate rather
   than a normal public-web certificate chain.
3. The user enters the six-character code shown on that television. The
   protocol binds the pairing proof to the participating device identities.
4. The app stores the TV certificate fingerprint only after the TV acknowledges
   the pairing proof.
5. Subsequent command sessions require the saved fingerprint. An unexpected
   certificate change stops reconnection and requires explicit pairing again.
6. The session negotiates capabilities before enabling supported commands.

TLS 1.2 and TLS 1.3 are attempted separately for compatibility. TLS 1.0 and 1.1
are not enabled. The reviewed implementation uses code-bound pairing and
fingerprint continuity as its TV trust mechanism; it does not rely on public
certificate authorities or certificate calendar dates for that device identity.
Initial pairing should therefore take place on a trusted network with the
intended television visible to the user.

## Runtime and build configuration

| Item | Reviewed configuration |
| --- | --- |
| Application language | Java |
| Java compilation level | 17 |
| Minimum Android API | 26 |
| Compile and target API | 36 |
| Build system | Gradle / Android Gradle Plugin |
| External runtime libraries | None declared in the reviewed app build file |
| Mandatory server or user account | None in the reviewed app |

Network I/O runs away from the UI thread. Reconnection applies increasing retry
delays while the application is in the foreground. Returning to the foreground
can reconnect to a remembered TV. A changed address can be rediscovered, while
the saved TV identity must still match.

## Boundaries

The app sends remote commands directly to the selected TV on the local network.
It does not provide infrared, Bluetooth, ADB or an internet relay. App-launch
links are interpreted by the TV; opening kasynets.com is a separate user action
that launches the phone's browser. The TV's own streaming traffic is outside
the remote application's data path.

These are implementation observations, not results from an independent security
audit or a comprehensive hardware test campaign.
