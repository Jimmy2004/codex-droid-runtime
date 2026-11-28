# codex-droid-runtime

Prebuilt, signed runtime packages for the Codex Droid Android app (Android arm64, API 29+):
Codex Core (built from official openai/codex, Apache-2.0), base tools (ripgrep, curl, git, sh helpers) and CPython.

- Every release ships `manifest.json` + `manifest.json.sig` (Ed25519). The app verifies the signature with a pinned public key, then each package's size and SHA-256.
- Public key:
```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA3cEtuavsgrOdUqiSA8HncT0vsoMX/+NpYKS+QVcrFF4=
-----END PUBLIC KEY-----
```
- Corresponding source / build scripts for each release are attached as `runtime-build-sources-*.tar.gz` (includes the GPL-2.0 git source).
- Not affiliated with or endorsed by OpenAI.
