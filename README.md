# Cryptosquid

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
