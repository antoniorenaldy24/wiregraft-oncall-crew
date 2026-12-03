# Kiro Crew App — Tasks

> Hand-written. Requirements: `requirements.md`. Design: `design.md`. Execute tasks in dependency order; ignore calendar dates and never apply a cut line unless explicitly instructed.

- [ ] 1. Genesis commit in period on the same GitHub account; `app.json`
  - _Requirements: REQ-CR-05_
  - _Gate: GO-18_
- [ ] 2. Backend verifying `X-Crew-Proxy` HMAC on every request
  - _Requirements: REQ-K-01_
  - _Gate: GO-18_
- [ ] 3. `APPROVER_MODE=demo` (forward + pairing code) and `keyed` (local key, never committed)
  - _Requirements: REQ-CR-01_
  - _Gate: GO-13, GO-18_
- [ ] 4. Signing endpoint on Crew-agent denylist
  - _Requirements: REQ-CR-02_
- [ ] 5. Approval card (vendored bundle, iframe fallback [VERIFY-BUILD])
  - _Requirements: REQ-CR-03_
- [ ] 6. Refuse → Markdown issue draft (no auto-post)
  - _Requirements: REQ-CR-04_
- [ ] 7. GO-18 on clean Kiro profile; README install incl. enabling third-party apps
  - _Requirements: REQ-CR-05_
  - _Gate: GO-18_
