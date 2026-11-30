# ADR-0150: lessons from TwinDesk (ideas only, clean-room)

Status: accepted (2026-11-30, owner: "KVM va handoff ham kirsin") · Stream: shared · Backlog: §12 TD1–TD11, TD-B3–TD-B4 · Builds on: ADR-0005, ADR-0007, ADR-0010, ADR-0050, ADR-0061, ADR-0075 · Sources: [references.md](../references.md)

## Context

The owner asked us to study TwinDesk (github.com/InukaAsith/TwinDesk, v3.2.1, commit `2318e5a2d`) in depth and to
say which of its features Vutric can take. TwinDesk joins computers and phones into "one desk":

- one mouse and keyboard for every computer;
- clipboard and files;
- screen and app streaming;
- phone calls and texts;
- a web client with no app.

It is built on Electron for each OS, with helpers in Swift, C# and C and one piece in Rust (the UDP input lane).
It has about 330K lines and went from version 0.1 to 3.2 in six weeks.

TwinDesk is GPL-3.0 and Vutric is Apache-2.0. **We take ideas, never code.** This is the same clean-room rule as
ADR-0010 §3. We read the source but did not run it, so its performance numbers are the project's own claims.

## Decision

| # | Decision | Why | Where |
|---|---|---|---|
| 1 | The hello and welcome messages carry a **capability set**. If a field is missing, the peer cannot do that. Screens hide a feature the peer lacks and say why | Each feature falls back on its own, and old and new builds keep working together | W3 protocol, TD1 |
| 2 | Pointer moves are sent as **running totals** in unreliable QUIC datagrams, and the last move is sent again at +8 and +24 ms. Clicks and keys are numbered, sent both on a stream and as a datagram, and applied exactly once, in order | A lost datagram costs nothing, and a click is never lost or doubled | ADR-0075 / F15, TD2 |
| 3 | A session is a **byte pipe that can move** between BLE, Wi-Fi and cable without ending (resume) | This is the missing piece of offline any-to-any (ADR-0005) | R3, R4, R5, F6, TD3 |
| 4 | BLE is the control channel. A big transfer **brings up Wi-Fi Direct or a hotspot on demand**, which is taken down after it has been idle for a while | Big files go fast without a router, and the radio is not kept on | R3, R4, Rb, TD4 |
| 5 | Big files are sent as **parallel ranges, hashed while they stream**. The hashes travel inside the encrypted session | Faster transfers, and a clean resume after a drop | Rb, TD5 |
| 6 | **Quiet links**: when both sides are idle, the keep-alive slows from every few seconds to every few minutes | Saves phone battery | D1, A4, TD6 |
| 7 | **Pairing lockout** after 5 failures in 10 minutes, a limit on unauthenticated connections from one address, and a timeout | More hardening on top of ADR-0050 and ADR-0061 | S-series, TD7 |
| 8 | The browser page gets a **local CA limited by nameConstraints** to `.local` names and private IPs, a `.local` name per device with alias probing, and a PWA | A stable HTTPS address on an iPhone that has no app | C2 / F16, TD8 |
| 9 | Over USB, media that needs UDP falls back to a **local relay that uses only TCP** | Cable mode stays reliable | R5, R5a, TD9 |
| 10 | **KVM**: one mouse and keyboard for every paired computer. The pointer crosses a screen edge onto the next computer, and keys follow it. It builds on decisions 1 and 2. The rules from ADR-0075 apply: trusted peers only, off by default, and no input into the secure desktop (UAC, lock screen). There is always a way back: a fixed shortcut returns the pointer home. A lost link, sleep or wake brings the pointer home and releases any held key | Owner asked for it on 2026-11-30. Sleep/wake recovery and focus pop-ups are the places TwinDesk breaks (issues #337, #327, #321, #283), so they are tested from day one | TD10; Windows W2, Linux W4, macOS W5, wire W3 |
| 11 | **Handoff**: carry what you are doing to another device. Phase 1: a browser tab's URL and a video's position, picked up on the other device with one tap. Phase 2: a document, either as a copy or by opening the original through the session. A file path never leaves the device; only the content or a one-time handle crosses. Reading the active tab needs an OS permission (UI Automation, AT-SPI, Android Accessibility, Apple Events), so it is opt-in per app | Owner asked for it on 2026-11-30. It fits the "throw" idea: you throw the thing you were doing, not only a file | TD11; wire W3, phone W1/W6, desktop W2/W4/W5 |

**For the owner to decide (TD-B):**

- A mesh of three or more devices.
- The phone as a UHID keyboard, so that the phone's own keyboard layout applies.

**Not taken:**

- calls, SMS and Bluetooth HFP;
- scrcpy with secure settings granted over ADB;
- a KVM that runs as a SYSTEM service;
- BankGuard;
- virtual display drivers and the virtual webcam;
- the AirPlay receiver, which is a GPL UxPlay port and unwraps the FairPlay key;
- an Electron and WebRTC media layer.

These need very broad permissions, carry legal risk, need drivers, or work against the lightweight goal. TwinDesk
reports about 147 MB of RAM; the Vutric Slint desktop app uses 6.3 MB (ADR-0030).

**Already in Vutric:**

- TwinDesk's clipboard sharing is our F12, and its notification sharing is our F13 (ADR-0014, ADR-0065).
- Its pairing check, a 6-digit code where one side commits first, is our ADR-0050.

## Consequences

- Decisions 1–11 are open backlog rows §12 TD1–TD11. Each one is built in the stream that owns it and gets its own measurement.
- KVM (TD10) needs TD1 and TD2 first. Its targets are measured, not assumed: pointer latency on LAN, recovery after sleep/wake, and focus pop-ups on each OS.
- Handoff (TD11) starts with tabs and video positions. Documents come later and need their own ADR on how the original is opened safely.
- The KDE Connect scope limit in ADR-0062 is still in force for that adapter: these features use Vutric's own protocol only.
- Decisions 3, 4 and 5 should wait for the real Wi-Fi numbers N2–N7, because they are measured against those numbers.
- The full study, in Uzbek with file references into TwinDesk, is kept outside the repo.
