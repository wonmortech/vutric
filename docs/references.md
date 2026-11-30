# References: projects Vutric took ideas from

Vutric is licensed Apache-2.0. We take **ideas, never code**, from these projects. We never copy code that is
under GPL or under an unknown license. Protocol adapters are written clean-room (ADR-0010 §3). Each row says what
we took and where it is in our docs.

## Main inspiration

| Project | Link | What we took | Where |
|---|---|---|---|
| Canopy "Portal" (closed source, macOS + iPhone) | https://getcanopy.pro | The core idea: throw a photo off the phone's edge and it lands on the computer with an effect. We do not copy its name, branding or effects | README, CLAUDE.md, F18 |
| TwinDesk (GPL-3.0) | https://github.com/InukaAsith/TwinDesk | The capability set; running-total pointer datagrams; a session that moves between transports; Wi-Fi Direct on demand; parallel hashed ranges; quiet links; pairing lockout; a local CA for the browser page; a TCP relay over USB; KVM; handoff | ADR-0150, backlog §12 |

## Sharing apps we talk to or learn from

| Project | Link | What we took | Where |
|---|---|---|---|
| LocalSend | https://github.com/localsend/protocol | A compatibility adapter, multicast discovery, and the lesson that the first screen must be simple | C1, F17, F19, R1 |
| Quick Share / NearDrop | https://github.com/grishka/NearDrop | A Quick Share adapter and a device shortcut in the Share sheet | C3, F2, ADR-0056 |
| Quick Share security research | https://github.com/SafeBreach-Labs/QuickShell | Mistakes to avoid when accepting files | ADR-0010 |
| KDE Connect | https://github.com/KDE/kdeconnect-kde | A share adapter; ring my phone; the phone as a mouse; clipboard and notifications | C4, F12–F15, ADR-0062 |
| Warpinator | https://github.com/linuxmint/warpinator | An adapter for Linux Mint users | C5 |
| magic-wormhole | https://magic-wormhole.readthedocs.io/en/latest/dilation-protocol.html | A code-phrase transfer adapter and the dilation protocol | C7, ADR-0067 |
| croc | https://github.com/schollz/croc | Studied; we decided not to build the adapter | C6, ADR-0067 |
| PairDrop / Snapdrop | https://github.com/schlagmichdoch/PairDrop | Receiving in a browser with no app, and sending across different networks | C2, F5, F16 |
| sendme (iroh) | https://github.com/n0-computer/sendme | A reference for file transfer on iroh | TM (research/transfer-methods.md) |
| OpenDrop / OWL (AirDrop research) | https://github.com/seemoo-lab/opendrop · https://github.com/seemoo-lab/owl | Why we cannot join AirDrop or AWDL | TM, ADR-0010 |
| Flying Carpet | https://github.com/spieglt/FlyingCarpet | Wi-Fi Direct and hotspot transfer across platforms, with no router | TM, R3, R6, R7 |
| Briar | https://briarproject.org/how-it-works/ | Transports that work with no internet: Bluetooth and Wi-Fi | TM, ADR-0007 |

## Transport, discovery and pairing

| Project | Link | What we took | Where |
|---|---|---|---|
| iroh | https://iroh.computer | QUIC with TLS 1.3, dialling by key, relays, mDNS lookup | ADR-0005, ADR-0006, `crates/vutric-net` |
| Tailscale (DERP, NAT traversal) | https://tailscale.com/blog/nat-traversal-improvements-pt-1 | How hole punching and relays work | TM, relay.md |
| txqr | https://github.com/divan/txqr | Animated QR codes that carry data | TM, R9 |
| libcimbar | https://github.com/sz3/libcimbar | High-density colour codes (studied) | R9 |
| ggwave | https://github.com/ggerganov/ggwave | Sending a short code as sound | R9a |
| peertalk | https://github.com/rsms/peertalk | Connecting an iPhone over a USB cable | R5, ADR-0070 |

## Rendering and UI

| Project | Link | What we took | Where |
|---|---|---|---|
| wgpu | https://wgpu.rs | The GPU overlay and effects | ADR-0004, architecture.md |
| wlr-layer-shell / gtk4-layer-shell | https://wayland.app/protocols/wlr-layer-shell-unstable-v1 · https://github.com/wmww/gtk4-layer-shell | The Linux overlay on Wayland | original-brief.md, ADR-0090 |
| Slint | https://slint.dev | Desktop windows (6.3 MB of RAM) | ADR-0030 (W2 branch) |
| flutter_rust_bridge | https://lib.rs/crates/flutter_rust_bridge | The bridge from the Rust core to the Flutter mobile app | ADR-0009, `crates/vutric-mobile` |

When we take an idea from another project, we add its row here in the same commit as the ADR or backlog line that
uses it.
