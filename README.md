# WireGraft On-Call Crew App

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

> **Status: in development for Kiroween 2026.** Kiro Crew app that is the human approval surface for WireGraft: it shows the approval card, collects dry-run (A1) and enforce (A2) approvals, and drafts upstream issues for refused changes. Specification: `.kiro/specs/crew-app/` (generated from the main repo's `SSOT-Kiroween.md` §4.4 and §11).

It needs a running WireGraft API: the hosted sandbox or a local `make demo` from the main `wiregraft` repository.

## Install on a clean Kiro profile

Exact menu names are [VERIFY-BUILD]; they are confirmed in gate GO-18 and this section is updated with the evidence.

1. Open Kiro with a clean profile (no other Crew apps installed).
2. **Enable third-party Crew apps** in Kiro's settings. They are disabled by default, and this app will not appear until they are enabled.
3. Add this app from its repository (the app manifest is `app.json` at the repo root).
4. Configure the backend:
   - `WIREGRAFT_API_URL` = the sandbox API URL, or `http://localhost:<port>` for `make demo`.
   - `APPROVER_MODE=demo` (default, keyless; for judges).
5. Open the WireGraft Operating Room, claim a room, and note the 6-character **pairing code**.
6. In the Crew app, enter the pairing code. Approvals from this app now bind to that room.
7. Approve the dry run or the enforce step when the card appears. Demo approvals are labeled "Demo approval (unauthenticated session)".

### Keyed mode (builder and production use)

- `APPROVER_MODE=keyed` signs approvals with a private key loaded from `APPROVER_KEY_PATH`, a path **outside** this repository. Never commit the key.
- The signing endpoint is on the denylist for Crew agents; only this app's own dashboard session can trigger signing.

## Security notes

- Every backend request is checked with the `X-Crew-Proxy` HMAC header.
- Refused changes produce a Markdown issue draft; the app never posts it automatically.

## License

Apache-2.0, see [`LICENSE`](LICENSE).
