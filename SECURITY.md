# Security

This holds for every repository of GlyphexOS: the system, the apps, the desktop program and the website.

## Reporting a problem

Please do **not** describe it in a public issue. Open the **Security** tab of the repository it concerns
and press **Report a vulnerability**:
[the system](https://github.com/GlyphexOS/GlyphexOS/security),
[an app from the App Store](https://github.com/GlyphexOS/apps/security),
[GlyphexOS Desktop](https://github.com/GlyphexOS/desktop/security).
If the button is not there, open an issue that says only that you found a security problem and how to
reach you, without any details.

A report made with that button is seen only by the maintainer. Say which version it is, what an attacker needs (your Wi-Fi? the
card? a prepared book?) and what they get. Steps to repeat it help most. Leave real passwords, keys and
books out of it.

This is a spare-time project of one person. Expect an answer within a week, usually sooner. When it is
fixed, the update goes out marked as important, and you are named in the notes unless you would
rather not be. There is no money to pay for reports.

## Which versions get fixes

The newest one. Readers update themselves over Wi-Fi (*Settings › System update*).

## What to expect from GlyphexOS

Known limits, not bugs:

- **Apps are trusted.** They run without a fence between them, and the permissions in a manifest are
  information. Only add app sources of people you trust. Apps in the official source are read before
  they go in.
- **The card is the reader.** Whoever has the SD card can change the system on it. Encrypted homes
  (AES-256, gocryptfs format) keep your files unreadable, but a changed system could wait for your PIN.
- **A short PIN is a short PIN.** Use a password if you worry about somebody who copies the card.
- **FTP is not encrypted** and, if you set no password, open to everybody in your network. It is meant
  for your Wi-Fi at home and can be switched off.
- **Updates** come over HTTPS from GitHub and are checked against the checksum published with them. They are
  not signed separately.

What we would very much like to hear about: code that runs because of a book, picture, web page, feed
or message; ways around the lock or the encryption; keys or passwords that end up in a log; anything on the
network that reaches the reader without being asked.
