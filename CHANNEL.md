# Firefox update distribution channel

This public repository is reserved for Mozilla-signed **unlisted** Firefox extension releases and Firefox update metadata. Source code and signing credentials remain in the private `vaheli/chatgpt-sound-notifications` repository.

Planned public artifacts:
- `updates.json`: Firefox update manifest referencing an HTTPS download URL.
- `releases/<version>/chatgpt-sound-notifications.xpi`: Mozilla-signed XPI.

Release safeguards:
1. Never publish source code, tokens, Mozilla credentials, logs, or unsigned builds.
2. Publish and verify the signed XPI before changing `updates.json`.
3. Preserve the existing Gecko ID and use increasing version numbers.
4. Test a real Firefox upgrade before claiming automatic updates work.

GitHub Pages activation, publishing automation, and cross-repository credentials are **not configured** by this change.
