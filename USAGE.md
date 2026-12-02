# Using an authorized private build

There is no public APK or installation package in this repository. These
instructions are for people who already have an authorized private build.
They follow the implemented interface and connection flow; the author's
household confirms successful general use, not every command on every TV.

## Before connecting

- Use an Android phone meeting the private build's minimum API 26 requirement.
- Use a TV with a compatible Android TV Remote Service V2 implementation.
- Turn the television on and put both devices on the same trusted local network.
- Ensure the network permits devices to communicate; isolated guest networks
  can prevent discovery and pairing.

## Pair and connect

1. Open **Connect your TV**. The app searches for compatible televisions.
2. Select the intended TV. If discovery finds nothing, enter the TV's address
   from its network settings. No household address is published here.
3. Choose **Pair** and look at the intended television's screen.
4. Enter all six displayed characters, including letters A–F where shown,
   and confirm. Do not share that code.
5. Wait for the connected status. Try directions, OK, Home, Back and volume.
6. Later connections can reuse the saved pairing identity. If the TV reports a
   different identity, use **Pair again** only after confirming the intended TV.

Interface wording can vary with the chosen language and private build.

## Control notes

| Control | Dependency |
| --- | --- |
| Navigation and media keys | The TV service and active app must accept the requested command. |
| Keyboard | First focus a text field on the TV; text acceptance depends on the TV app. |
| YouTube / Netflix shortcut | The app must be installed and support launching through the requested link. |
| Channel buttons | The active TV/input application must support channel commands. |
| Power | A network-asleep TV cannot reliably receive a Wi-Fi wake command. |

## Connection problems

Check that the TV is on, both devices use the intended network and the address
is current. A VPN, client isolation or network restrictions can prevent local
communication. Discovery failure does not establish that the TV is compatible;
the required Remote V2 service must be available.

For a failed code exchange, request a fresh code and check all six characters.
For a changed TV identity, confirm the device before pairing again. The app's
**Connection details** view can help explain TLS and connection failures.

Diagnostics can include private device/network details. Keep raw records
private and share only redacted descriptions. Do not post credentials, TV codes,
certificate material or local network addresses to public GitHub pages.

Broader compatibility testing is planned. See [development status](STATUS.md).
