# Kodama

**木霊 (kodama)** — in Japanese folklore, a spirit said to live in old trees
and answer back when you call into the forest; the same word is also the
ordinary Japanese noun for *echo*. Both meanings fit: this app forms only
where devices are close enough to hear each other, answers back, and
disappears the moment they're not.

Kodama is a temporary, local coordination layer that forms
automatically between nearby smartphones. Devices discover each other over
Bluetooth LE, prove who they are, open an encrypted channel, and exchange
data — with no internet, no account, and no server anywhere.

Every action that touches the mesh, in or out, passes through the
**Guardrail Engine**: a first-class, user-controllable policy system.
Nothing sensitive happens without an explicit, explainable decision, and
every decision is written to a local audit log the user can read.

> **Status: early development.** Phase 1 (core connectivity) is
> substantially built and unit-tested, but has not yet been run between two
> physical phones. See [Current state](#current-state) for an honest
> breakdown of what works and what doesn't.

## Why

Existing mesh and offline messengers optimise for reachability and treat
safety as an afterthought. Kodama starts from the opposite
assumption: **default deny**, every block explained in plain language, and
every decision recorded where the user can check it.

The test we hold features to is: *would a non-technical person understand
what this app just did, and why?*

## Core principles

1. **Default deny** — anything not explicitly allowed is blocked.
2. **User understanding** — every blocked or sensitive action is explainable in plain language.
3. **No central account required** for basic use.
4. **Battery and privacy first.**
5. **Capability-based** — devices advertise short-lived capabilities, not open access.
6. **Auditability** — every significant decision is logged locally, readably.
7. **Continuous shipping** — small, frequent, verifiable commits.

## Current state

**Working and unit-tested**

- Wire protocol: framing, chunking to the negotiated BLE MTU, reassembly
  with bounded memory and hostile-input handling.
- Cryptography: P-256 ECDH, HKDF-SHA256 (checked against RFC 5869
  vectors), AES-256-GCM with per-direction keys, monotonic nonces, and
  replay rejection.
- Device identity: P-256 ECDSA keypair generated in the Android Keystore;
  the private key is non-extractable.
- Authenticated handshake binding ephemeral keys to long-term identities.
- Guardrail Engine: safety floor, user-configurable rules, category
  defaults, and an audit log entry for every decision.
- `MeshManager`: the single choke point between the radio and the app.
- Durable storage for the audit log, verified-peer decisions, and shared
  lists, with atomic writes, corruption recovery, and fail-closed trust
  loading.
- Shared lists that merge correctly after devices edit them while apart,
  with convergence verified by property tests.
- Short-lived capability advertisement, filtered and expiry-capped on
  receipt.
- QR-code verification: scan to confirm a conversation's peer, or
  pre-authorise a stranger before ever connecting. The codec is fully
  tested; the on-device scan flow (camera, third-party scanner activity) is
  not.
- File transfer with automatic expiry, up to 200 KB per file (see
  docs/adr/0004-file-transfer.md). Offer/accept/decline/data all tested
  end to end over the real mesh stack, including the ask-the-user flow;
  the Android file-picker/save-file UI (Storage Access Framework) is not
  yet exercised on a device.
- Encryption at rest: every persisted file (audit log, trust decisions,
  lists, capabilities, file drops) is sealed with AES-256-GCM before it
  touches disk, via a non-extractable Android Keystore key. See
  docs/adr/0005-encryption-at-rest.md. The record-format logic is fully
  tested; the real Keystore-backed cipher, like the Keystore identity key,
  cannot be unit-tested outside a device.
- Conversation history that survives restarts, with bounded retention —
  applied to the live in-memory state as well as what's persisted, so a
  single long session can't outgrow the same 500-message-per-peer bound
  as a restart would.
- Group status / coordination board: short, self-expiring status updates
  ("at the north gate") broadcast to connected peers, with a
  verified-only policy option. Deliberately not persisted — a stale
  status is misleading, not just wasted space. Tested both as a state
  machine in isolation and end to end over the real mesh stack.
- An opt-in foreground service so the mesh can keep running when the app is
  not in front.
- Bluetooth LE transport: symmetric scan/advertise, GATT client and server,
  serialised writes, MTU negotiation.
- UI: onboarding, nearby devices, chat, audit log, and policy settings.
- Per-peer inbound rate limiting in the Guardrail Engine (50 requests /
  10s per peer, non-configurable by the user), closing part of the
  battery-exhaustion gap in docs/THREAT_MODEL.md #6.

**Not built yet**

- Multi-hop relay and store-and-forward (messages only travel one hop).
- Wi-Fi Direct/Aware transport.
- iOS.

**Not yet verified**

The two-device flow has been exercised end to end in an in-memory
integration test, but never over real radios between two physical phones.
Treat BLE behaviour as unproven until it has been.

## Security summary

- Identity keys live in the Android Keystore and cannot be extracted.
- Sessions use ephemeral keys, so past traffic stays protected if a device
  is later compromised.
- The handshake proves the far end holds the private key it claims — but
  **not** who is holding the phone. That gap is closed by comparing the
  short fingerprint in person. Until then the UI marks a peer *unverified*,
  and says why.
- The advertised Bluetooth payload contains no stable, user-identifying
  name, to limit passive tracking.

Details and rationale: [docs/adr/0001-cryptography.md](docs/adr/0001-cryptography.md)
and [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md).

## Tech stack

- **Kotlin Multiplatform** for all shared logic: Guardrail Engine, protocol,
  crypto, identity, mesh orchestration, domain models.
- **Compose Multiplatform** (Material 3) for UI, Android first.
- **Android** (primary): Bluetooth LE, Android Keystore, JCA.
- **iOS** (later): Core Bluetooth, same shared core.

No third-party cryptography library — the primitives come from the platform
and the composition (HKDF, transcripts, session handling) is our own shared,
tested code. The one external dependency in the Android app is ZXing, for
generating and scanning QR verification codes — a rendering detail, not a
security primitive; the codec it renders is our own and is fully tested.

## Project layout

```
kodama/
├── shared/          # KMP core
│   └── src/commonMain/kotlin/os/proximity/shared/
│       ├── capability/ # what a device offers, and for how long
│       ├── crypto/     # primitives interface, HKDF, SecureSession
│       ├── domain/     # Peer, ChatMessage, Conversation
│       ├── files/      # file transfer state machine and persistence
│       ├── guardrail/  # engine, rules, policy catalog, audit log
│       ├── identity/   # device identity, trust store
│       ├── lists/      # shared list CRDT and repository
│       ├── mesh/       # MeshTransport interface, MeshManager
│       ├── protocol/   # framing, chunking, envelopes
│       ├── session/    # handshake, transcripts
│       ├── status/     # status board: domain model, StatusBoardManager
│       └── storage/    # FileStore, at-rest encryption
├── androidApp/      # Android app
│   └── src/main/kotlin/os/proximity/android/
│       ├── mesh/       # BLE transport
│       ├── verification/ # QR code generation
│       ├── files/      # ContentResolver read/write helpers
│       └── ui/         # screens, components, theme
└── docs/            # architecture, threat model, policy design, ADRs
```

## Building

Use **JDK 17** and **Android SDK Platform 35**. Set `JAVA_HOME` to the JDK
and `ANDROID_HOME` to your SDK directory, or configure the SDK in Android
Studio. The Gradle 8.9 wrapper fails during startup with JDK 25. Check
`./gradlew --version` if your editor and terminal use different JDKs.

Build the app and run the shared tests together. A passing shared suite
alone can miss a compile error in an Android screen.

```bash
./gradlew :shared:testDebugUnitTest :androidApp:assembleDebug
```

In Windows PowerShell, run
`.\gradlew.bat :shared:testDebugUnitTest :androidApp:assembleDebug`.
The APK is at `androidApp/build/outputs/apk/debug/androidApp-debug.apk`.
### Two-phone smoke test

Use two BLE-capable phones, ideally one on Android 8�11 and one on
Android 12 or newer. Install the debug APK on both. Use test names and
a short disposable status message.

1. Finish onboarding. Dismiss the permission prompt on one phone. It
   should stay on **Find nearby phones**. Try **Open app settings**,
   grant access and return. The nearby screen should open without a restart.
2. On Android 8�11 allow location for scanning and turn on Location.
   On Android 12 or newer allow Nearby devices. Enable Bluetooth on both.
3. Start discovery on both phones. Confirm that each sees the other,
   then connect and approve the request. Compare fingerprints in person.
4. Share a status. Check the audit log for **Share your status** on the
   sender and **Receive a status update** on the receiver. Swap roles.
5. Record the Android versions, phone models, build commit and first
   failing step. Keep personal identifiers and message contents out of reports.

If Gradle cannot run in your environment (it needs a loopback socket for
its daemon, which some sandboxes block), the same suites can be compiled
and run directly:

```bash
powershell -ExecutionPolicy Bypass -File tools/verify-shared.ps1
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Threat model](docs/THREAT_MODEL.md)
- [Guardrail policy design](docs/GUARDRAIL_POLICY.md)
- [ADR 0001 — Cryptography](docs/adr/0001-cryptography.md)
- [ADR 0002 — Local storage](docs/adr/0002-storage.md)
- [ADR 0003 — Shared lists](docs/adr/0003-shared-lists.md)
- [ADR 0004 — File transfer](docs/adr/0004-file-transfer.md)
- [ADR 0005 — Encryption at rest](docs/adr/0005-encryption-at-rest.md)
- [Changelog](docs/CHANGELOG.md)

## License

TBD.
