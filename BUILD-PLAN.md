# Build plan: cl-passkey

The implementation plan from [PITCH.md](PITCH.md), arranged as milestones,
the tasks in each milestone and the steps in each task. Each milestone waits
for the maintainer's approval before it starts. Choices the pitch leaves open
(its "Assumptions" section) are marked as such and wait for the maintainer.

## Milestone 0: Novelty survey

Done on 2026-12-16 (metadata method); see [SURVEY.md](SURVEY.md).

## Milestone 1: Skeleton

1. Set up the build environment.
   - Install SBCL and Quicklisp in the maintainer's preferred order.
   - Load cl-falsify from source.
2. Lay out the system.
   - Write the `.asd` with the main system and a `/tests` system using cl-falsify.
   - Define the packages.
   - Define the condition hierarchy: `webauthn-error` and its subclasses (such as `origin-mismatch`, `challenge-mismatch`, `bad-signature`, `counter-regressed`).
3. Start the documentation.
   - Add `docs/` stubs for the hand-written Markdown API docs.

## Milestone 2: Encodings

1. Base64url.
   - Encode and decode without padding.
   - Round-trip and rejection properties.
2. Strict CBOR subset.
   - Decode definite lengths only, with canonical integer sizes.
   - Reject indefinite lengths, non-canonical sizes, duplicate map keys and trailing bytes, with a property for each.
   - Open choice (pitch Assumption 5): an internal decoder of about 150 lines, or a dependency on `cbor`.
3. DER integer pair.
   - Read the two integers of a DER-encoded ES256 signature.
4. COSE_Key.
   - Convert COSE_Key to ironclad keys for ES256, EdDSA (Ed25519) and RS256.

## Milestone 3: Authenticator data and client data

1. Authenticator data.
   - Parse every field and flag (RP ID hash, user-present, user-verified, backup flags, sign counter, attested credential data).
2. Client data.
   - Strict UTF-8 and JSON checks for `clientDataJSON`.
   - Read type, challenge, origin, `crossOrigin` and `topOrigin`.
3. Origin and RP ID rules.
   - Implement the rules, including subdomains and `topOrigin`.

## Milestone 4: Sign-in (WebAuthn section 7.2)

1. `verify-authentication`.
   - Check `clientDataJSON` (type `webauthn.get`), the RP ID hash and the flags.
   - Verify the signature over `authenticatorData ‖ SHA-256(clientDataJSON)` with the stored key.
   - Return the new counter and flags for the application to store.
2. Signature algorithms.
   - ES256 (COSE −7), EdDSA with Ed25519 (−8) and RS256 (−257), through ironclad.
3. Sign-counter rules.
   - Report a counter that fails to increase as a condition, never accept it silently.
4. Tests.
   - One failing test per check in section 7.2.
   - Property: changing any single byte of a valid response is rejected.

## Milestone 5: Registration (WebAuthn section 7.1)

1. `verify-registration`.
   - Parse `clientDataJSON` (type `webauthn.create`) and decode the attestation object.
   - Check the RP ID hash, the user-present and user-verified flags, the backup flags' consistency and the algorithm.
   - Return a `credential` (ID, COSE public key, sign count, transports, backup state, AAGUID, attestation format).
2. Attestation statements.
   - `none` and `packed` self-attestation.
3. Test vectors.
   - Check the licence of the WebAuthn Level 3 test vectors (section 16) before using them (pitch Assumption 3).
   - The W3C vectors for `none` and `packed` self-attestation pass on every Lisp in CI.
   - One failing test per check in section 7.1.

## Milestone 6: Options

1. Registration and authentication options.
   - `registration-options` and `authentication-options`, returning a plist or hash table for the application to serialise.
   - Challenge from a secure random source, RP ID, user handle, allowed algorithms, `userVerification`, `residentKey`, timeout.
2. Challenges and credentials.
   - Challenge generation and expiry helpers.
   - Excluded and allowed credential IDs.

## Milestone 7: Examples and docs

1. Example.
   - A complete Hunchentoot example, with the few lines of browser JavaScript it needs.
2. Documentation.
   - README, with an "About this library" section crediting Claude as author and the maintainer.
   - Hand-written Markdown API docs in `docs/`.
   - A plain list of what is and isn't verified.
3. Security review (suggested in pitch Assumption 6).
   - The maintainer, or someone the maintainer trusts, reviews the verification code before any release.

## Milestone 8: Later, optional

Only if the maintainer wants them.

1. Certificate-chain attestation.
   - `packed` with a certificate chain, `fido-u2f`, `tpm`, `android-key` and `apple`.
   - X.509 parsing and a trust store.
2. FIDO Metadata Service.
