<div align="center">

<img src="hero.jpg" alt="Kasynets AI Solutions — KASYNETS SMART REMOTE 1.0.1. Real Problems. Real Engineering. Zero Ads." width="100%">

# KASYNETS SMART REMOTE 1.0.1

**An ad-free Android TV remote built for a real household.**

![Showcase version 1.0.1](https://img.shields.io/badge/showcase-1.0.1-20C7E8?style=flat-square)
![Android API 26 minimum](https://img.shields.io/badge/Android-API%2026%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Native Java](https://img.shields.io/badge/native-Java-3978D8?style=flat-square)
![Source code private](https://img.shields.io/badge/source-private-64748B?style=flat-square)
![Advertising none](https://img.shields.io/badge/advertising-none-20C7E8?style=flat-square)

[Overview](#a-small-problem-worth-solving) · [Capabilities](#what-the-app-does) · [Architecture](ARCHITECTURE.md) · [Usage](USAGE.md) · [Privacy](PRIVACY.md) · [Kasynets](https://kasynets.com)

**We don't just talk about technology. We build solutions.**

</div>

> **Public technical showcase · Private source code.** This repository presents the product, its design and its engineering approach. It contains documentation and original presentation assets. Application source code, APKs, signing material and credentials are not published. No open-source license is granted. See [NOTICE](NOTICE).

## A small problem worth solving

Our family lost the television remote. We tried Android remote-control apps, but the ones we tried were overloaded with advertising. A simple task—controlling our own television—had become unnecessarily frustrating.

So we built **KASYNETS SMART REMOTE**: an Android application that sends commands directly to a compatible Android TV over the local network, without advertising interruptions or a cloud account.

**Kenan Muratović**, creator of **Kasynets AI Solutions**, reports successful testing on the family's TCL Android television and continued use at home. That is the product's real starting point: one household problem and a working solution. It is not a claim of universal TV compatibility or an independent certification.

The project reflects the same practical approach behind the software and automation work presented at **[kasynets.com](https://kasynets.com)**: understand the problem, build a useful tool, test it in context and improve it.

## What the app does

The following capabilities are present in the reviewed private implementation. Individual commands also depend on the television, its remote service and the active TV application.

| Area | Implemented capability |
| --- | --- |
| Local connection | Discover compatible TVs using DNS-SD/mDNS, or enter the TV's network address manually. |
| Pairing | Enter the six-character code displayed on the television; remember its identity after confirmation. |
| Navigation | Direction pad, OK, Home, Back, Menu, Settings and Input controls. |
| Everyday controls | Volume, mute, channel controls, number pad and power command. |
| Media | Play/pause, stop, previous/next and seek controls. |
| Text input | Send typed text to a selected TV text field when the TV app supports it. |
| App shortcuts | Request YouTube or Netflix launch when installed and supported by the TV. |
| Reconnection | Retry interrupted connections while the app is in the foreground. |
| Interface | Native dark interface with Bosnian, English, Hungarian, German and Ukrainian resources. |
| Connection support | Connection status, pairing feedback and local diagnostics. |

**Power is device dependent:** waking a TV from deep standby is not guaranteed when its network service is asleep. Text input, app shortcuts and channel commands require support on the TV side.

## Engineering at a glance

| Layer | Approach |
| --- | --- |
| Android client | Native Java UI; Java 17 compilation configuration. |
| Network discovery | Android Network Service Discovery using DNS-SD/mDNS. |
| Device communication | Android TV Remote Protocol V2 over a direct local connection. |
| Transport | Mutual TLS; TLS 1.2 and TLS 1.3 connection attempts. |
| Device identity | AndroidKeyStore client key and saved TV certificate fingerprint after code-confirmed pairing. |
| Local state | Private application preferences for the selected TV, language and connection state. |
| Build configuration | Gradle / Android Gradle Plugin; minimum API 26, compile and target API 36 in the reviewed private build. |

The reviewed app declares no external runtime dependencies or advertising/analytics SDKs. See the [architecture notes](ARCHITECTURE.md) for the trust model and its limits.

## Compatibility and evidence

| Item | What is established |
| --- | --- |
| Household TV | Successful use on the author's TCL Android television, reported by the author. The exact model is not documented here. |
| Android phone baseline | Android 8.0 / API 26 minimum in the private build configuration. This is a build requirement, not a tested-device matrix. |
| Target platform | Android 16 / API 36 in the reviewed private build configuration. |
| Other Android TV / Google TV devices | Potentially compatible when they expose Android TV Remote Service V2; not verified across brands or models. |
| Other platforms | iOS, Samsung Tizen, LG webOS, infrared and Bluetooth remote control are not established capabilities of this app. |

**Development status:** a working personal application under active private development. This repository is a portfolio presentation, not a public binary release or an open-source distribution.

**Version note:** this presentation retains the requested **1.0.1** product label. The latest private materials reviewed include a subsequent **1.0.2** pairing fix. Technical notes describe that reviewed implementation; they do not imply that every behavior was verified in the earlier build. No release tag or downloadable build is published here.

### Visual evidence

The header is an original conceptual brand illustration, not an app screenshot. No authenticated app screenshots suitable for this publication were available in the reviewed materials. A real-device screenshot gallery is planned; no mockup is presented as proof of the interface.

## Using an authorized private build

1. Connect the Android phone and compatible TV to the same trusted local network; turn the TV on.
2. Open **Connect your TV** and select a discovered television, or enter its address from the TV's network settings.
3. Choose **Pair** and enter all six characters shown on the TV.
4. Wait for the connected status, then try navigation, Home, Back and volume.
5. On later visits, select the paired TV and connect again.

These steps follow the implemented interface and pairing flow. Access to a privately supplied build is required; **there is no APK download in this repository**. See [usage and troubleshooting](USAGE.md).

## Privacy and security

- TV discovery and remote commands use the local network; the reviewed app has no mandatory cloud backend, account, subscription, advertising or analytics service.
- The pairing private key is generated in AndroidKeyStore and is non-exportable through the app's key implementation.
- Pairing codes are not retained. The TV identity is saved only after the television acknowledges the code-bound pairing exchange; later remote connections must match the saved certificate fingerprint.
- The reviewed configuration disables application backup and data transfer. The app does not request camera, microphone, contacts or location permissions.
- Local diagnostics can contain device/network details. Review and redact them before sharing; never post a TV code, private address, certificate or credential publicly.
- Opening the optional **kasynets.com** link launches the browser. The browser and any TV streaming app have their own network behavior and privacy policies.

This describes implementation choices, not an independent security audit. See [privacy details](PRIVACY.md) and [security reporting](SECURITY.md).

## Roadmap — planned, not shipped

- [ ] Publish authentic, privacy-reviewed real-device screenshots.
- [ ] Document a broader physical-device and TV-firmware compatibility matrix.
- [ ] Refine pairing guidance, recovery messages and onboarding.
- [ ] Evaluate accessibility and large-text behavior on physical phones.
- [ ] Explore dedicated profiles for multiple household TVs.
- [ ] Evaluate a controlled distribution process, subject to a separate publishing decision.

These are development intentions, not commitments or availability dates. See [development status and roadmap](STATUS.md).

## Project discussion

Read the [launch announcement](https://github.com/muratovick06-alt/kasynets-smart-remote/discussions/1) in **Announcements**.

Questions about the product, device compatibility or the engineering approach are welcome in [GitHub Discussions](https://github.com/muratovick06-alt/kasynets-smart-remote/discussions). Please share device models and general observations, with personal and network details removed. This showcase does not accept application-source contributions.

## Author and ownership

**Kenan Muratović** (Kenan Muratovic) · **Kasynets AI Solutions**  
Portfolio and contact: **[https://kasynets.com](https://kasynets.com)**

This is an independent, unofficial application. It is not affiliated with or endorsed by Google, TCL, YouTube or Netflix. Product names belong to their respective owners.

**Copyright © 2026 Kasynets AI Solutions. All rights reserved.**
