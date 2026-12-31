# Cryptosquid

## Contact

- **X:** [@The_Cryptosquid](https://x.com/The_Cryptosquid)
- **Nostr:** [Cryptosquid](https://njump.me/nprofile1qy88wumn8ghj7mn0wvhxcmmv9uq3xamnwvaz7tmsw4e8qmr9wpskwtn9wvhsqg9dc5fhl8u85v7p7frpxj0uk7j6fcjme43s2p56x9uwjejtz4fxrys8gruf)
- **Keybase:** [cryptosquid](https://keybase.io/cryptosquid)

## Donations

If my work is useful to you, you can support it with Bitcoin:

- **PayNym:** [+equalspeaker60](https://paynym.rs/+equalspeaker60)
- **Lightning address:** `cryptosquid@bitbox.cash`

[`contact.asc`](contact.asc) holds these contact and donation details, signed with the GPG key below. To check it:

```sh
curl -s https://github.com/The-Cryptosquid.gpg | gpg --import
gpg --verify contact.asc
```

## Signing keys

### GPG: Cryptosquid

Used for signed commits, email and file signatures.

- **Fingerprint:** `3B54 45D9 D19F BE21 E975  D37A 9A41 A358 915B 1CCA`
- **Download:** <https://github.com/The-Cryptosquid.gpg>

### StartOS package signing key

Ed25519 key used by `start-cli` to sign the StartOS packages (`.s9pk`) I build and publish.

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEArX/T4Z0sGgRcUFvR2efZ3c3jDE9aRWO4qnVW9fwbOtM=
-----END PUBLIC KEY-----
```

Files: [`keys/startos-signing-key.pub.pem`](keys/startos-signing-key.pub.pem), plus a detached signature by the Cryptosquid GPG key, [`keys/startos-signing-key.pub.pem.asc`](keys/startos-signing-key.pub.pem.asc).

To check that this key is mine:

```sh
curl -s https://github.com/The-Cryptosquid.gpg | gpg --import
gpg --verify keys/startos-signing-key.pub.pem.asc keys/startos-signing-key.pub.pem
```

The output should say `Good signature from "Cryptosquid <thecryptosquid@proton.me>"`, made by the fingerprint above.
