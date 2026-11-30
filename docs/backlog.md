# Backlog: everything we have decided or promised, in one list

Rule: nothing that the owner asked for or a research document proposed may live only in a chat. It goes here
with its source and phase. Status: `[x]` done · `[~]` built, not yet verified on real devices · `[ ]` open.
A line is removed only when a new ADR drops it, and the ADR is then named in the line.

Sources:

- ADRs `0001`–`0010` in [decisions/](decisions/)
- [protocol.md](protocol.md)
- reports [0.1](reports/phase-0.1-windows-overlay.md) and [0.2](reports/phase-0.2-network.md)
- research documents (Uzbek):
  - [transfer-methods.md](research/transfer-methods.md) (`TM §n`)
  - [airdrop-alternativa.html](research/airdrop-alternativa.html) (`AA §n`)
  - [vutric-stack-tavsiya.html](research/vutric-stack-tavsiya.html) (`ST §n`)
  - [vutric-arxitektura.html](research/vutric-arxitektura.html), the state on 2026-11-18
- [original-brief.md](research/original-brief.md)
- How the work is split between parallel sessions: [workstreams.md](workstreams.md)
- Projects that ideas were taken from: [references.md](references.md)

## 0. Right now (closing spike 0.2)

| # | Item | Source | Status |
|---|---|---|---|
| N1 | Try the gallery-first APK on a real phone: gallery, multi-select, "Ulanib yuborish", Settings, forwarding received files | ADR-0008 | [~] the APK is built (W1, ADR-0013: release APK arm64 + x64, 78.2 MB); device run = ADR-0011/0012/0013 checklists, items 1–27; ADR-0014 adds 28–38; rebuilt with the `:compat` process: 86.7 MB |
| N2 | Preview latency on real Wi-Fi, router WAN unplugged, both directions: p50 < 40 ms, p95 < 80 ms | roadmap 0.2, ADR-0005 | [ ] |
| N3 | Connect by the link's IP:port with multicast blocked | report 0.2 | [ ] |
| N4 | iPhone 16 Pro ⇄ Windows with a fresh IPA: same numbers, watch the iOS "Local Network" prompt | TM §4.5 | [ ] |
| N5 | Phone ⇄ phone (two Android devices) and desktop ⇄ desktop | ADR-0005 | [ ] |
| N6 | 1 GB file over 5 GHz and 2.4 GHz, over LAN and hotspot: MB/s, CPU, battery; target ≥ 30 MB/s on 5 GHz LAN | AA §10 | [ ] |
| N7 | Release-build file speed (today 46.6 MB/s is a debug build on loopback) | ADR-0006 | [ ] |
| N8 | Commit today's work (gallery, settings screen, ADR-0008/0009/0010, backlog, research HTMLs) to PR #6 | session 2026-11-18 | [x] |
| N9 | Finish the 0.2 report with measured numbers → owner go/no-go | roadmap | [ ] |

## 1. Our own routes (ADR-0007, TM §2, §4.2)

| # | Route | Phase | Status |
|---|---|---|---|
| R0 | Same network + internet direct/relay (n0) | 0.2 | [x] |
| R1 | Stronger LAN finding:<br>• every address in the QR: link-local IPv6, 169.254, tethering subnets<br>• unicast probe<br>• opt-in subnet scan<br>• LocalSend-style multicast inside `224.0.0.0/24`<br>• iOS `localNetworkDenied` detection, with a screen that explains it<br>• AP-isolation detection: internet works, no peer answers | 1 | [~] ADR-0052, `lan.rs`, `beacon.rs`, tests `beacon_unicast.rs`; QR now ranks Wi-Fi before virtual adapters (measured); real AP-isolated network and iOS denial still to check |
| R1a | Captive-portal and guest-Wi-Fi message: "this network keeps devices apart", then offer R2/R3 | TM §2.5 | [~] API: `lan::diagnose` -> `Unreachable` + `key()` + `next_routes()`; captive portals (ADR-0068): `captive::classify`/`check` against our own relay's `/generate_204`, `Unreachable::Captive` + `NextRoute::SignIn`; tests `captive` (core, net), `relay_path.rs::our_relay_answers_the_captive_check`, `lan::tests::verdicts`, fuzz `captive_answer`; screens are W1/W2; a real hotel/guest portal is left · phone (W1): `diagnose_link` after a failed link dial (beacon probe + captive check against our relay), failure screen words the key, the login URL and next routes (ADR-0014 #9; `pure_test` diagnosis text); device step: checklist 37 |
| R2 | Our own `iroh-relay`: ACME TLS, rate limit, on a Vutric domain; n0 only as fallback; route badge and live speed; publish what the relay operator can see (Syncthing lesson) | 1 (Phase 1 does not ship on n0) | [~] ADR-0053, `crates/vutric-relay`, `docs/relay.md`, `Relays` + `Peer::bind_with`, `Session::relay_url` / `traffic` + `Speed`; test `relay_path.rs`; `docs/relay.md` names the `/generate_204` check and the big-file rule (ADR-0068); production domain and server wait for the owner |
| R3 | Hotspot:<br>• Android LocalOnlyHotspot; the QR carries SSID, password and ticket<br>• iPhone joins with `NEHotspotConfiguration`<br>• Windows, Linux and macOS join<br>• a Windows host through `NetworkOperatorTetheringManager`<br>• fallback for MIUI/HarmonyOS without LOHS<br>• iOS may fall back to a saved network | 1–3 | [~] Core: ADR-0058, `vutric_core::hotspot` (link keys, `WIFI:` QR, checks), tests in `hotspot.rs`, fuzz `pairing_ticket`; opening/joining the hotspot is W1 (`LinkManager`, I5) and W2 (Windows), real devices left · phone (W1): LOHS host with `hotspot_link` QR + `wifi_qr` camera QR, join via `WifiNetworkSpecifier` + `bindProcessToNetwork`, restart, leave on close (ADR-0013 #6); device step: ADR-0013 checklist 20 |
| R4 | BLE for finding and handshake only: rotating IDs (never contact hashes); carries the ticket and hotspot keys; wake-up; ≤ 64 KB payloads | 1–3 | [~] ADR-0071: `vutric_core::ble` (10-byte advert, 15-min rotating id from a key given only to paired devices via `Message::BleKey`, GATT `BlePayload` Link/Wake ≤ 64 KiB in MTU chunks, `LinkHello` for Wi-Fi Aware/Direct), `TrustStore::set_ble_key`; desktop central `vutric-net` feature `ble` (`btleplug` 0.13.5, BSD-3); W6 hook `Peer::link_hello`/`connect_on_link`; tests `ble::tests` + 3 proptest properties, `tests/link_hook.rs`, fuzz `ble_frames`; no radio run yet: phone GATT server W6/W1 #27 |
| R5 | USB cable: Android ADB reverse / tethering / AOA; iPhone usbmuxd (peertalk), after an App Review check | 1–3 | [~] ADR-0070: USB tethering found automatically (`usb::usb_links`/`watch`/`find_phone`, `Medium::Usb` first in the QR, badge Kabel); ADB reverse through a loopback relay (`usb::adb`, `Session::is_relayed` false on loopback); CLI `usb`, `usb --adb`; tests `usb::tests` (fake interfaces), `adb::tests`, `tests/adb_fake.rs`, `vutric-relay/tests/usb_loopback.rs`, fuzz `adb_devices`; AOA dropped, iPhone usbmuxd researched only (owner question); real phones left: W1 #21, daemon W2 #22 |
| R5a | Ethernet / Thunderbolt / USB4 cable between two computers (link-local IPv6 + mDNS) | 1–2 | [~] ADR-0068: self-assigned addresses of cable-only links now go into the QR (`lan::cable_links`, `lan::self_assigned_addrs`; iroh left them out), zone-less `fe80::` expanded by the dialer, "Kabel" badge (ADR-0060); tests `lan::tests::self_assigned_addresses_join_the_hints`, `route_badge.rs::zone_less_link_local_hint_connects` (live path on `fe80::`); a real cable between two computers is left |
| R6 | Wi-Fi Aware within one platform: Android 8+; iOS 26+ with a Network.framework adapter (unverified) | after 3 | [ ] |
| R7 | Wi-Fi Direct: Android ⇄ Android, Android ⇄ Windows | after 3 | [ ] |
| R8 | Encrypted cloud handoff (opt-in): S3-compatible storage, key in the link fragment, expiry, size limit; iOS background URLSession | opt-in | [ ] |
| R9 | Animated QR (libcimbar, ≤ 33 MB, ~106 KB/s); TXQR as a lighter option | opt-in | [ ] |
| R9a | Pairing code by sound (ggwave, 8–16 B/s), code only | idea | [ ] |
| R10 | iPhone ⇄ Android Wi-Fi Aware, re-checked every quarter | watched | [ ] |
| Rx | "Avtomatik" order: same network → internet direct → our relay → offer hotspot, Aware or cable; plus a route picker (Avtomatik, Faqat shu tarmoq, Internet orqali, Tarmoqsiz, Bluetooth) | ADR-0006 §2 | [x] engine: ADR-0060, `vutric_core::route` (`Picker::plan`, `Badge`), `Settings.route`, `Reach::for_picker`, `Session::badge`; tests `route.rs`, `lan::tests::badges_follow_the_link`, `tests/route_badge.rs`. Picker screens are W1/W2; Bluetooth answers `NotBuilt` until R4 · phone (W1): [~] picker in Sozlamalar + chip in the connect sheet, rows from `route_plan`, badge in the peer sheet (ADR-0013 #4; tests `waysFor`, screens_test); device step: checklist 15, 16, 24 |
| Rb | Big files: consider `iroh-blobs` for verified streaming; never push 10–100 GB through the relay | TM §2.6 | [~] ADR-0068: `route::Bulk` (ask above 2 GiB, refuse above 10 GiB on a relayed path), `transfer::send` refuses with `TooBigForRelay` after waiting 10 s for a direct path, `Session::bulk`/`is_relayed`/`wait_direct`; iroh-blobs not adopted (reasons in ADR-0068); tests `route::tests::bulk_limits_only_apply_to_relayed_paths`, `transfer::tests::relay_guard_waits_for_a_direct_path_then_refuses`, `relay_path.rs::bulk_verdict_follows_the_live_path`; the ask dialog is W1/W2; a relay-only real network is left · phone (W1): `bulk_verdict` before every send, ask above 2 GiB, refuse above 10 GiB, `bulk.too_big` from the engine guard (ADR-0014 #10; `companion_compat_test` dialogs); device step: checklist 38 |
| R11 | (W3) Connect without the QR: typed IPv4 address or 8-character short code, resolved through the beacon, always confirmed with the 6-digit code (#9) | 1 | [~] ADR-0059, `vutric_core::code`, `vutric_net::find`, tests `find_typed.rs`, `code.rs`; the code over multicast on a real LAN is left (multicast does not loop back on one host) · phone (W1): "Kod yoki manzil" page, short code under our QR, six-digit check (ADR-0013 #2, #3; `catch.rs`); phone-to-phone by code works since #13 (ADR-0014 #3, `catch.rs` scenario 5); device step: checklist 17–19, 29 |
| Rn | Not built, on purpose: Bluetooth Classic, NFC P2P, LoRa, bulk data over ultrasound | ADR-0007 | — |

## 2. Other apps' protocols (ADR-0010)

| # | Adapter | Phase | Status |
|---|---|---|---|
| C1 | LocalSend v2.1 (now v2.2, re-read 2026-11-18), send and receive: desktop, Android; iOS in 3; macOS in 5. Built in `crates/vutric-compat-localsend` (ADR-0054); real-app test waits for M5 | 1 | [~] · phone (W1): Android send/receive through the `:compat` process (ADR-0014 #6, #7), device step: checklist 34 |
| C2 | Browser page, no app needed, upload and download (LocalSend "Web share" / qrcp). Built on the LocalSend receiver (ADR-0055), checked in real Chromium; real phones wait for M5 | 1 | [~] |
| C3 | Quick Share LAN mode (NearDrop `PROTOCOL.md`): Windows 1, Linux 2, macOS 5; labelled "eksperimental" until it has survived 2 Quick Share releases. Receiver built in `crates/vutric-compat-quickshare` (ADR-0056); real Android test waits for M5; sending to Android needs the BLE wake-up (W2) | 1/2/5 | [~] |
| C4 | KDE Connect v8, share plugin: desktop, Android. Built in `crates/vutric-compat-kdeconnect`, hosted in `vutric-compat` (ADR-0062); tests `tests/interop.rs`, `roundtrip.rs::kdeconnect_through_the_sandboxed_process`, fuzz `kdeconnect_packet`; real KDE Connect (Linux, Android) test waits for M5 | 2 | [~] · phone (W1): Android send and pair answer through the `:compat` process (ADR-0014 #7), device step: checklist 35 |
| C5 | Warpinator (gRPC, group code) | 2 | [ ] |
| C6 | croc (PAKE, relay) | 2 | [ ] parked: no written protocol, only Go source, so a clean-room adapter is not possible (ADR-0067 §C6); owner question 2026-11-18 |
| C7 | magic-wormhole (mailbox + transit), text and one file both ways. Built in `crates/vutric-compat-wormhole`, hosted in `vutric-compat` (`WormholeSend`/`WormholeReceive`, ADR-0067) | 2 | [~] tests `tests/interop.rs` (6, against the real `wormhole` 0.24.0 and its mailbox/relay servers; CI job `Interop`), `wormhole_process.rs` (through the sandboxed process), fuzz `wormhole_messages`; left: UI (W1/W2), public servers, a phone, other implementations (wormhole-william, Warp) · phone (W1): send/receive by code on "Boshqa ilovalar", hidden unless the route uses the internet, labelled as internet (ADR-0014 #8); device step: checklist 36 |
| C8 | Adapter rules:<br>• clean-room code, no GPL copying<br>• foreign peers are always asked about unless pinned<br>• visible only in receive mode; "everyone" ends after 10 min<br>• sandboxed process for pre-auth parsing<br>• fuzzer per adapter<br>• real-app interop test per adapter<br>• protocol version re-read before writing the adapter | 1+ | [ ] |
| C9 | Settings `compat.*`: per-adapter `enabled` (LocalSend and browser on by default) and `pinned`: `vutric_core::storage::Compat` (ADR-0054) | 1 | [x] |
| Cn | Not possible: AirDrop, Continuity, Samsung/Huawei/Mi Share, Xender/SHAREit/Zapya/Send Anywhere/Blip/Feem, Phone Link, Nearby Sharing (ADR-0010 §2) | — | — |
| C10 | (W3) Compat adapters on the phone: the `vutric-compat` loop as a library (`serve`), run in an Android `:compat` process, driven by `Adapter::attach` over a socket pair (#11) | 1 | [~] ADR-0066; tests `tests/library_mode.rs` (in-memory stream both ways; Unix socket pair in CI); W1 wiring (service, JNI entry, bridge) and an Android build + real LocalSend/KDE Connect on a phone are left · phone (W1): `CompatService` in `:compat`, Binder descriptor handoff, JNI `CompatNative.serve` → `serve_socket_fd`, `compat_start` → `attach_socket_fd`, received paths re-checked (ADR-0014 #6, #7); release APK builds; device steps: checklist 34–35 |
| W5-C1 | (W5) LocalSend (C1) and Quick Share (C3) on macOS: the engine crates' tests run on the macOS CI runner (`macos-desktop.yml`, Intel and Apple silicon); `_FC9F5ED42C8A._tcp` and `_vutric._udp` in the app's `NSBonjourServices`, Local Network text in Uzbek (ADR-0112). Foreground use without the daemon: bridge `vutric-mac-compat` started by the menu-bar agent's switch, receive from LocalSend and Quick Share, send to LocalSend devices (ADR-0117); the daemon takes it over later (W2 #28, #30); Quick Share's QR for Android (NearDrop style) is W3 engine work | 5 | [~] · real-Mac step: ADR-0117 checklist (LocalSend 1.18 and an Android Quick Share sender send to the Mac, the Mac sends to LocalSend) |

## 3. Security (ADR-0005, ADR-0007 §2, report 0.2, TM §3)

| # | Item | Phase | Status |
|---|---|---|---|
| S1 | Trust store of paired keys: an unknown device needs an explicit OK | 1 | [x] ADR-0050, `vutric_core::trust`, `vutric_net::trust`, `tests/trust_gate.rs` |
| S2 | Commit-then-reveal numeric comparison before mDNS pairing is offered (today the 6 digits are shown, not confirmed) | 1 | [x] ADR-0050, `vutric_core::sas`, `Session::pair_code`/`pair_finish` |
| S3 | Default: only trusted devices can send; "everyone" switches off after 10 min | 1 | [x] ADR-0050, `Visibility`, `Peer::accept_with` (UI toggles: W1/W2) |
| S4 | Fuzz the framing and the `Offer` parser in CI (protocol-aware) | 1 | [x] ADR-0051, `fuzz/` (7 targets then, 17 on 2026-11-18: every adapter, companion messages, magic-wormhole, captive check), `.github/workflows/fuzz.yml`; found 2 `sanitize` bugs |
| S5 | Every route: bounded fixed frames before auth, same encryption for every frame type, 6-digit TLS-exporter code | all | [x] ADR-0061 audit of every route; Quick Share pre-auth frames capped at 16 KiB (`conn::tests::preauth_frames_are_small_until_the_gate_opens`); LocalSend and Quick Share have no 6-digit code by protocol (deviation in ADR-0061); KDE Connect row in ADR-0062, magic-wormhole row in ADR-0067 |
| S6 | Privacy line on screen A1: "Fayllar shifrlangan, faqat siz va qabul qiluvchi ko'radi"; the Lan-only setting brings back "Hech narsa internetga chiqmaydi" | 1 | [~] engine: `Picker::privacy_lines` (ADR-0061, test `privacy_line_only_promises_what_is_true`); the line on screen A1 is W1 · phone (W1): on the home screen, connect sheet and under the picker (ADR-0013 #5, test `the S6 lines say exactly what ADR-0061 says`); device step: checklist 15 |
| S7 | The device name is never published to lookup | 0.2 | [x] |
| S8 | (W3) The listener knows how the dialer pairs: one-time secret in the QR proven by `PairProof`, or the six digits; nothing else is trusted (#13) | 1 | [x] engine: ADR-0064, `sas::link_proof`, `pairing::with_secret`/`secret_in`, `Peer::connect_link`, `Session::pair_intent`; tests `tests/pair_intent.rs` (5), fuzz `pairing_ticket`. Phone and daemon wiring: W1/W2 (steps in ADR-0064) · phone (W1): [~] secret in the QR while the pairing window is open, `connect_link`/`prove_link`, listener `pair_intent` → ticket / six digits / refused / guest (ADR-0014 #1–3; `catch.rs` scenarios 5, 6, 8); device steps: checklist 28–30 |

## 4. Storage settings (ADR-0007 §4, ADR-0008)

| # | Item | Status |
|---|---|---|
| T1 | On the phone screen: accept mode, gallery + album + keep copy, split by type, subfolder, keep tree, conflicts | [~] all in Sozlamalar, written back whole through `put_settings` (ADR-0012/0013); device step: ADR-0012 checklist 6 |
| T2 | Save folder of the user's choice: Android SAF (`SafStore`), iPhone Files bookmark, desktop folder dialog; a missing folder falls back to the default and tells the user once. Engine: fallback + told once (ADR-0057); `SaveRules.android_tree` keeps the SAF tree URI + label (#8, test `android_tree_is_kept_and_checked`); SAF/bookmark/dialog = W1/W2 | [~] phone (W1): the tree is `save.android_tree` in settings, old `ui.json` value migrated (ADR-0013 #7); device step: ADR-0012 checklist 6–7 |
| T3 | Per-device overrides (`devices`) on the device detail screen. Engine: `DeviceRules`, `rules_for`, `set_device_rules` with id check and cap (ADR-0063, test `device_rules_are_checked_and_bounded`); the screen is W1/W2 | [~] phone (W1): `DevicePage` (ADR-0013 #8, `catch.rs` scenario 6, screens_test); device step: checklist 21–22 |
| T4 | Free-space guard (refuse when < 1 GB would remain), checking app storage too on phones. Engine: guard checks target and app storage (ADR-0057) | [~] |
| T5 | After receiving: notification / open file / open folder / nothing. Engine: `After::action` (ADR-0057); hosts carry it out | [~] |
| T6 | Unfinished parts kept 7 days (1–30, "delete now"); history 90 days. Engine: `disk::sweep_parts` (ADR-0057); hosts schedule it, history expiry with the history store | [~] |
| T7 | "Ask" option for name conflicts. Engine: `Conflict::Ask` + `SaveTo.ask` (ADR-0057); screens = W1/W2 | [~] |
| T8 | Desktop settings window with the same groups in the same order | [ ] |
| T9 | Versioned schema with migrations from the first release. Bump rule and one migrate step per version; saving over a newer file keeps its unknown fields and version (ADR-0063, tests `a_newer_file_keeps_what_we_do_not_know`, `round_trip_damaged_and_missing`, `migrate_clamps`) | [x] |

## 5. Desktop (roadmap Phase 1–2, ADR-0009 §4, ST §3–5)

| # | Item | Phase | Status |
|---|---|---|---|
| D1 | `vutric-daemon`:<br>• tray menu: Telefonni ulash, Sozlamalar, To'xtatib turish, Chiqish<br>• toast: Ochish / Papkada ko'rsatish<br>• IPC (named pipe)<br>• autostart<br>• ≤ 30 MB idle | 1 | [ ] |
| D2 | Overlay cards ("Qabul qilasizmi?", progress ring, "tushdi") drawn in the overlay, ≤ 16 ms, clickable without focus; fallback is a small Flutter window | 1 | [ ] |
| D3 | QR pairing window | 1 | [ ] |
| D4 | Flutter desktop windows (settings, history, devices, big send window), separate process, 0 MB when closed | 1 | [ ] |
| D5 | Send from the desktop: drag onto the Send Zone; Explorer menu "Vutric bilan yuborish"; Share contract | 1 | [ ] |
| D6 | Settings UI: effect, Send Zone (left/right/top), duration, save folder, autostart | 1 | [ ] |
| D7 | MSIX + winget; installer firewall rule for the Private profile; first-run hint for Public networks | 1 | [ ] |
| D8 | Overlay checks: NVIDIA and AMD dGPU, multi-monitor with mixed DPI, Windows 11; choose the monitor | 1 | [ ] |
| D9 | GPU needing over 2 s to start: the first fling must not be refused | 1 | [ ] |
| D10 | Linux: `vutric-host-wlr` (KDE, wlroots, COSMIC), GNOME 46/50 extension + D-Bus, systemd user unit, one-time extension checklist, Nautilus/Dolphin scripts, StatusNotifier, `.deb` + PPA, extensions.gnome.org | 2 | [ ] |
| D11 | macOS: `NSPanel` overlay, notarised `.dmg` · (W5) overlay host `crates/vutric-host-mac` + `vutric-mac-probe` (ADR-0110), menu-bar agent (ADR-0111), Share extension + Services (ADR-0112), universal `.app` → `.dmg`, Developer ID + notarytool waiting for the secrets (ADR-0113); display-link pacing for ProMotion (ADR-0114), icon drawn from the brand mark (ADR-0116); CI: `.github/workflows/macos-desktop.yml`. Daemon side: W2 #28, #29, #30 | 5 | [~] · real-Mac steps: the checklists at the end of ADR-0110–0117 |

## 6. Android (ADR-0009 §2, roadmap Phase 1)

| # | Item | Status |
|---|---|---|
| A1 | Gallery-first home, multi-select, one send button | [~] |
| A2 | Onboarding + permissions; QR scan with manual IP as fallback | [~] manual fallback = "Kod yoki manzil" (IPv4 or short code, ADR-0013 #3); device step: checklist 17, 19 |
| A3 | `ShareEntry`: Share target and sharing shortcuts for paired devices | [~] |
| A4 | `TransferJob`: user-initiated data transfer job (14+), `dataSync` foreground service before that | [~] |
| A5 | `VutricTile`: Quick Settings "receive mode" | [~] |
| A6 | `LinkManager`: hotspot (1), Wi-Fi P2P and Aware (later) | [~] host and join (ADR-0013 #6); device step: checklist 20 |
| A7 | `Nearby`: NSD + MulticastLock (1), BLE (R4) | [~] |
| A8 | `SafStore`: SAF folder and MediaStore move after verification | [~] tree now kept in Rust settings (ADR-0013 #7) |
| A9 | Fling screen: velocity threshold, spring back, haptic | [~] |
| A10 | History with progress and resend | [~] |
| A11 | Receive: Halqa in the app when open, otherwise a heads-up notification with a thumbnail; no `SYSTEM_ALERT_WINDOW` | [~] |
| A12 | `Companion` (notification mirroring) and `Clipboard`, opt-in | [~] (W1) off by default; clipboard and notices as `Message::Clipboard` / `Message::Notice` to a trusted peer only, allowlist picker (empty = nothing mirrored) (ADR-0014 #4, #5); device steps: checklist 31–33 |
| A13 | Kotlin `ForeignDiscovery` for LocalSend and KDE Connect | [~] (W1) discovery in the connect sheet (NSD, `isolatedProcess` parser); sending, receiving (always asked) and KDE Connect pairing through the `:compat` process on "Boshqa ilovalar" (ADR-0014 #6, #7); device steps: checklist 27, 34–35 |
| A14 | Apply the Claude Design UI (`design/claude-design/`) to every phone screen, improved where it falls short | [~] new screens (typed connect, pairing digits, route picker, device page) in the same tokens, 9 themes × 320 dp × 2x tested |

## 7. iPhone (ADR-0009 §3, roadmap Phase 3)

| # | Item | Status |
|---|---|---|
| I1 | Share Extension in SwiftUI (no Flutter), streaming through Rust | [ ] |
| I2 | Live Activity + widget ("PC'ga yuborish") | [ ] |
| I3 | App Intents: Siri, Shortcuts, Action button | [ ] |
| I4 | Discovery: `NWBrowser`/`NWListener` `_vutric._udp`, CoreBluetooth; `NSLocalNetworkUsageDescription`, `NSBonjourServices`, multicast entitlement request | [ ] |
| I5 | `NEHotspotConfiguration` join | [ ] |
| I6 | PhotoKit gallery, HEIC → JPEG option | [ ] |
| I7 | Files folder bookmark | [ ] |
| I8 | App Group + Keychain group shared by the app and its extensions | [ ] |
| I9 | Check whether `BGContinuedProcessingTask` (iOS 26) can keep a P2P transfer running | [ ] |
| I10 | TestFlight | [ ] |

## 8. Competitor features in one app (ST §9)

| # | Feature (who has it) | Where it is planned | Status |
|---|---|---|---|
| F1 | Send from the Share menu (AirDrop, Quick Share, LocalSend) | A3, I1, D5 | [~] |
| F2 | Device shortcut in the Share sheet (Quick Share) | A3 | [ ] |
| F3 | Find nearby devices automatically | R1, R4, A7, I4 | [ ] |
| F4 | No internet, no router | R3, R6, R7 | [ ] |
| F5 | Different networks over the internet (PairDrop) | R0, R2 | [x] (n0) |
| F6 | Resume after a drop | protocol | [x] |
| F7 | Background transfer with the app closed (Quick Share) | A4, D1 | [ ] |
| F8 | One-tap tile or button | A5, I2, D1 | [~] |
| F9 | Progress on the lock screen | A4 notification, I2 | [~] |
| F10 | Siri, Shortcuts, automation; desktop CLI | I3, `net-spike` CLI | [~] desktop CLI (W3, ADR-0069): `vutric-net-spike` `send`/`receive --json`/`ring`/`clipboard`/`notice`/`devices`, JSON events on stdout, exit codes, own trust file, pairs by the QR secret; test `apps/net-spike/tests/cli.rs` (2, two processes); daemon IPC later (W2 #19); Siri/Shortcuts = I3 |
| F11 | PIN mode and auto-accept (LocalSend, Quick Share) | S1, S3, ADR-0007 | [~] (auto-accept setting) |
| F12 | Clipboard sharing (KDE Connect, Apple) | A12 | [~] both ways as `Message::Clipboard` on a trusted session (ADR-0014 #4); device steps: checklist 31, 33 |
| F13 | Notifications mirrored to the PC (KDE Connect, Phone Link) | A12 | [~] opt-in, per-app allowlist, sent as `Message::Notice` to a trusted peer (ADR-0014 #4, #5); device step: checklist 32 |
| F14 | Ring my phone (KDE Connect) | Kotlin + Swift module, after Phase 1 | [~] wire and engine (W3, ADR-0069): `Message::Ring` (start 1–60 s / stop both ways), `vutric_core::ring` (trusted only, burst 3 then 1 per 20 s), `Session::ring`/`stop_ring`, CLI `ring`; tests `ring::tests`, `crates/vutric-net/tests/ring.rs` (3), `cli.rs`, fuzz `companion`; phone W1 #18, daemon W2 #19 |
| F15 | Phone as a mouse for the PC (KDE Connect) | Flutter + daemon input, later | [ ] |
| F16 | Receive with no app, from a browser link (LocalSend, PairDrop) | C2 | [~] |
| F17 | LocalSend compatibility | C1 | [~] |
| F18 | "Wow" throw effect (Canopy Portal, Mac only) | overlay | [x] Windows |
| F19 | Simple first screen with no setup (LocalSend lesson) | A1, A2 | [~] |
| F20 | (W3) Wire for F12/F13: `Message::Notice` and `Message::Clipboard`, caps, trusted-only, rate limit, kept across transfers (#12) | ADR-0065 | [x] engine: `vutric_core::companion`, `Session::send_notice`/`send_clipboard`; tests `message.rs::companion_bounds`, `companion.rs`, `tests/pair_intent.rs` (2), fuzz `companion`. Phone/desktop screens: W1/W2 · phone (W1): [~] both ways, trusted only, caps and rate limit applied on receive (ADR-0014 #4; `catch.rs` scenario 7); device steps: checklist 31–33 |
| W5-F1 | (W5) Send from the macOS Share menu, Finder Services, the Finder Quick Action and `vutric://send`, always confirmed by the agent; the Share menu also takes text and links (`Clipboard` to a paired device, `.txt` otherwise) | ADR-0112, ADR-0115, W2 #29 | [~] · built and unit-checked in CI; real-Mac step: ADR-0112 and ADR-0115 checklists |

## 9. Effects (effects.md)

| # | Item | Status |
|---|---|---|
| E1 | Halqa | [x] |
| E2 | Kometa: a streak with a particle tail | [ ] |
| E3 | Pufak: a refractive bubble that pops on landing | [ ] |
| E4 | Oddiy: a fast, quiet slide, also the reduce-motion choice | [ ] |
| E5 | Many files: the first one is thrown, the rest form a stack with a counter | [ ] |

## 10. Measurements owed (beyond §0)

| # | Measure | Source |
|---|---|---|
| M1 | Desktop UI spike: Flutter, Tauri and Slint, with LocalSend as the reference. Measure RAM (idle, open, after close), cold open ≤ 400 ms and fps | ADR-0009 |
| M2 | Share of direct versus relay connections (opt-in anonymous telemetry) | ADR-0007 §5 |
| M3 | LocalOnlyHotspot on 2.4 GHz versus 5 GHz | ADR-0007 §5 |
| M4 | iPhone ⇄ Windows and Android ⇄ Windows over LAN and hotspot | TM §4.5 |
| M5 | Each adapter against the real app it speaks to (C8) | ADR-0010 |

## 11. Later (owner decides)

- Multi-monitor targeting.
- Store listings: Play Store, App Store, Microsoft Store.
- The `vutric.io` domain: free on 2026-11-17, not registered.
- Dependabot PRs #2 and #3. They are open because of a startup failure; pollster 1.0 is an API break.
- The design brief for the ADR-0007 screens. It is kept with the design references, outside the repo.

## 12. Lessons from TwinDesk (ADR-0150 accepted, ideas only, clean-room; sources in [references.md](references.md))

| # | Item | Owner stream | Status |
|---|---|---|---|
| TD1 | Hello/welcome carry a capability set. A missing field means "cannot", and screens explain why a feature is missing | W3 | [ ] |
| TD2 | Pointer moves are running totals in QUIC datagrams, resent at +8 and +24 ms. Clicks and keys are numbered, sent on both paths and applied exactly once | W3 + W1 (F15, ADR-0075) | [ ] |
| TD3 | A session moves between BLE, Wi-Fi and cable without ending | W3 (R3, R4, R5, F6) | [ ] |
| TD4 | BLE is the control channel. Wi-Fi Direct or a hotspot comes up on demand for bulk data and goes down after an idle wait | W3 + W1/W6 | [ ] |
| TD5 | Files go in parallel ranges, hashed while streaming; the hashes travel inside the encrypted session | W3 (Rb) | [ ] |
| TD6 | Quiet links: keep-alive slows to minutes when both sides are idle | W2 (D1) + W1 | [ ] |
| TD7 | Pairing lockout (5 failures in 10 min), a per-address cap on unauthenticated connections, a timeout | W3 (S-series) | [ ] |
| TD8 | Browser page: a local CA with nameConstraints (`.local`, private IPs), a `.local` name per device with alias probing, a PWA | W3 (C2, F16) | [ ] |
| TD9 | Over USB, a local TCP-only relay when UDP cannot pass | W3 (R5, R5a) | [ ] |
| TD10 | KVM: one mouse and keyboard across paired computers. The pointer crosses the screen edge; trusted only, off by default, no secure-desktop input, a shortcut back home, and recovery after a lost link or sleep/wake. Needs TD1 and TD2 | wire W3; Windows W2, Linux W4, macOS W5 | [ ] |
| TD11 | Handoff: phase 1 is a tab URL and a video position; phase 2 is documents (own ADR). The file path never leaves the device, and reading the active tab is opt-in per app | wire W3; phone W1/W6; desktop W2/W4/W5 | [ ] |
| TD-B3 | A mesh of three or more devices | owner decides | — |
| TD-B4 | The phone as a UHID keyboard, so the phone's own layout applies | owner decides | — |
