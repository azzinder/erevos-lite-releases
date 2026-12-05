# Erevos Lite

**Just private messages and calls. No phone number, no account.**

Erevos Lite is only the private messages and calls of [Erevos](https://github.com/azzinder/Erevos), nothing else. You talk
with no phone number, no email and no account, with or without internet. It asks for as few permissions as possible. It
is part of Project Erevos by LPHL.

- **Talk:** messages, voice and video calls and groups, end-to-end encrypted (PQXDH with ML-KEM-768, the double
  ratchet, MLS for groups). You add people with a QR code, a link, a code or two phones side by side. Any chat can be
  exported as a text file.
- **With or without internet:** you choose how visible you are: **SPEED**, **ANONYMOUS** (only the server sees your
  address) or **INVISIBLE** (everything through Tor). Messages go through LPHL's server, a server of your own, or
  Nostr. With no internet they go over Bluetooth, Wi-Fi or LoRa.
- **Keep it to yourself:** everything on the phone is encrypted, with its own key for each space. There is a second
  password for a hidden space, a PIN for each chat and a panic button. One encrypted backup can go to a folder or to
  your own server, over WebDAV (such as Nextcloud) or SSH (SFTP).

There is no Phone, no SMS, no Collection and no camera. If you want those, use Erevos. Erevos Lite installs beside it,
and moving between them is done in **Settings → General → Updates**.

> [!WARNING]
> **Early work, not audited.** No one outside the project has reviewed the code or the cryptography yet.

## Download

`erevos-lite-android.apk` from the [releases](https://github.com/azzinder/erevos-lite-releases/releases), Android only.
Versions are **3.2.x**. It updates itself once you allow it, and only to builds signed with the same key as Erevos and
Erevos+. The SHA-256 of that key's certificate (`CN=Erevos, O=LPHL, C=GR`):

```
49:F0:D9:BE:60:09:2F:02:CF:27:C5:24:67:52:55:01:93:A6:7B:81:21:29:BF:53:41:79:53:B7:C8:79:8E:69
```

This repository holds only the releases. The source code is in [azzinder/Erevos](https://github.com/azzinder/Erevos),
the same code as Erevos, built without the parts Lite does not have
([docs/editions.md](https://github.com/azzinder/Erevos/blob/main/docs/editions.md)).

Free software, AGPL-3.0-or-later, with three additional terms. Website: [lphl.nekten.eu/erevos](https://lphl.nekten.eu/erevos).
