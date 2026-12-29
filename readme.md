# Awesome FIPS [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<img src="media/fips_banner.png" alt="FIPS" width="600">

> A curated list of resources, apps and projects for FIPS, the Free Internetworking Peering System.

FIPS is a self-organizing, end-to-end encrypted mesh network that uses Nostr keypairs as node identities. It runs as an overlay on the existing internet, or from the ground up over Ethernet, WiFi, Bluetooth, serial links and Tor, without any central infrastructure.

## Contents

- [Official](#official)
- [Learning](#learning)
- [Guides](#guides)
- [Public Mesh](#public-mesh)
- [Apps](#apps)
- [Tools and Integrations](#tools-and-integrations)
- [Libraries](#libraries)
- [Examples](#examples)
- [Articles](#articles)
- [Podcasts and Videos](#podcasts-and-videos)
- [Community](#community)
- [Related Projects](#related-projects)

## Official

- [FIPS](https://github.com/jmcorgan/fips) - Reference implementation in Rust, with the daemon, `fipsctl` and `fips-gateway`.
- [fips.network](https://fips.network) - Project website.
- [awesome.fips.network](https://awesome.fips.network) - Showcase of things built on FIPS, posted to Nostr by the project.
- [Releases](https://github.com/jmcorgan/fips/releases) - Packages for Linux, macOS, Windows, FreeBSD, OpenWrt and the AUR.
- [Changelog](https://github.com/jmcorgan/fips/blob/master/CHANGELOG.md) - Per-commit history of every release.
- [Security policy](https://github.com/jmcorgan/fips/blob/master/SECURITY.md) - How to report vulnerabilities privately.
- [FIPS on gitworkshop](https://gitworkshop.dev/npub1y0gja7r4re0wyelmvdqa03qmjs62rwvcd8szzt4nf4t2hd43969qj000ly/relay.ngit.dev/fips) - The repository mirrored over git-over-Nostr.

## Learning

- [Learn FIPS](https://learn.fips.network) - Guided introduction to FIPS concepts and setup.
- [Getting started](https://github.com/jmcorgan/fips/blob/master/docs/getting-started.md) - Install a node and join the mesh.
- [Tutorials](https://github.com/jmcorgan/fips/tree/master/docs/tutorials) - Step-by-step walkthroughs, from joining the test mesh to building a ground-up mesh.
- [Design documents](https://github.com/jmcorgan/fips/tree/master/docs/design) - Architecture, mesh, session and transport layers, spanning tree, Bloom filters and security.
- [Reference](https://github.com/jmcorgan/fips/tree/master/docs/reference) - CLI, configuration, control socket, Nostr event kinds and wire formats.

## Guides

- [Deploy a gateway](https://github.com/jmcorgan/fips/blob/master/docs/how-to/deploy-gateway.md) - Bring every device on a LAN onto the mesh through one router.
- [Diagnose reachability](https://github.com/jmcorgan/fips/blob/master/docs/how-to/diagnose-reachability.md) - Find out why two nodes can't reach each other.
- [Enable Nostr discovery](https://github.com/jmcorgan/fips/blob/master/docs/how-to/enable-nostr-discovery.md) - Find peers through Nostr relays instead of a static peer list.
- [Expose a Tor onion](https://github.com/jmcorgan/fips/blob/master/docs/how-to/deploy-tor-onion.md) - Peer over Tor.
- [Set up 802.11s mesh backhaul](https://github.com/jmcorgan/fips/blob/master/docs/how-to/set-up-80211s-mesh-backhaul.md) - Link OpenWrt routers into a wireless backbone.
- [Set up a Bluetooth peer](https://github.com/jmcorgan/fips/blob/master/docs/how-to/set-up-bluetooth-peer.md) - Peer two nodes over BLE.
- [Set up an open-access SSID](https://github.com/jmcorgan/fips/blob/master/docs/how-to/set-up-open-access-ssid.md) - Let phones and laptops join the mesh without configuration.
- [Write a native API client](https://github.com/jmcorgan/fips/blob/master/docs/how-to/write-a-native-api-client.md) - Talk to other nodes by npub without going through IP.

## Public Mesh

- [fipstr](https://search.fipstr.com) - Search engine for sites and services advertised on the mesh. [Source](https://github.com/lauri000/fipstr-search).
- [join.fips.network](https://join.fips.network) - Connect a node to the public test mesh.
- [map.fips.network](https://map.fips.network) - Map of public mesh nodes, showing which are closest to you.

## Apps

- [CruxCoach](https://github.com/CruxCoach/CruxCoach) - Android app for LED climbing boards that syncs playlists between phones over Bluetooth and FIPS, without internet.
- [fips2go](https://github.com/fr34aky/fips2go) - Android app that embeds the FIPS daemon as a VpnService, with per-app split tunneling and `.fips` DNS. Also on [Zapstore](https://zapstore.dev/apps/org.fips.android).
- [Metadesk](https://github.com/chebizarro/metadesk) - Remote desktop for people and AI agents, with video, input and accessibility-tree sessions carried between host and viewer over FIPS by an embedded node.
- [Myco](https://github.com/Origami74/myco) - Share apps phone to phone in a neighborhood, so they keep working offline over a FIPS mesh. Also on [Zapstore](https://zapstore.dev/apps/app.myco).
- [Nostr Vault](https://github.com/btcforplebs/nostr-vault) - Personal Nostr relay on phone, Mac and browser, reachable directly at its npub over FIPS.
- [Wingman](https://github.com/OtherStuffAI) - Human and agent workspace whose apps, backend and agent boxes talk over FIPS.

## Tools and Integrations

- [Archipelago](https://archipelago.builders) - Self-hosted Bitcoin node OS that uses FIPS to link home servers, federate with peers and reach its Android companion app.
- [fips-exit-gate](https://github.com/fr34aky/fips-exit-gate) - Paid SOCKS5 internet exit for the mesh, with npub-derived authentication.
- [fips-initramfs](https://github.com/jmcorgan/fips-initramfs) - Unlock a LUKS-encrypted server over the mesh during early boot, with no inbound reachability needed.
- [fips-shield](https://github.com/fr34aky/fips-shield) - Layer-7 protection for services exposed over FIPS, with profiles for Nostr relays, HTTP and TCP.
- [fipsd](https://github.com/pablof7z/fipsd) - Deterministic simulator for experimenting with and visualizing the FIPS protocol.
- [FipWave](https://github.com/sandwichfarm/fipwave) - Carry FIPS packets over sound, between laptop speakers and microphones.
- [OPNsense FIPS Backup](https://github.com/oleksky/os-fips-backup) - OPNsense plugin for encrypted router config backups over the mesh.
- [reticulum-fips-bridge](https://github.com/fr34aky/reticulum-fips-bridge) - Two-way bridge between FIPS and the Reticulum Network Stack.
- [Totem](https://github.com/totemize/totem) - Nostr-native modular hardware platform that uses FIPS for its mesh.

## Libraries

- [fips-mesh](https://crates.io/crates/fips-mesh) - Embed a FIPS node in a Rust program. The crate is `fips-mesh` and the library is imported as `fips`.
- [fips-ts](https://github.com/mmalmi/fips-ts) - TypeScript implementation of FIPS, wire-compatible with jmcorgan/fips over UDP; browser transports need a WebSocket/WebRTC peer.

## Examples

- [Kubernetes sidecar](https://github.com/jmcorgan/fips/tree/master/examples/k8s-sidecar) - Put a pod on the mesh with a FIPS sidecar.
- [Nostr relay sidecar](https://github.com/jmcorgan/fips/tree/master/examples/sidecar-nostr-relay) - Serve a strfry relay over FIPS.
- [Nostr relay over a mixnet](https://github.com/jmcorgan/fips/tree/master/examples/sidecar-nostr-mixnet-relay) - Serve a relay through FIPS and the Nym mixnet.
- [WireGuard sidecar on macOS](https://github.com/jmcorgan/fips/tree/master/examples/wireguard-sidecar-macos) - Run WireGuard over the mesh on a Mac.

## Articles

- [SEC-08: the YOLO++ report](https://sovereignengineering.io/blog/sec-08-the-yolo-report) - Sovereign Engineering cohort recap, including FIPS over sound and Totem rebuilt on FIPS.

## Podcasts and Videos

- [Citadel Dispatch #193: FIPS, Fixing the Internet](https://fountain.fm/episode/2luFagFMSN3J2IX7m4wj) - Node identity, encrypted traffic, peer discovery and sats-aware routing.
- [Open Markets Podcast #5: What the FIPS](https://fountain.fm/episode/eaQOAVu8jhFQUhqu3XTu) - Mesh networking for decentralized connectivity, local community resilience and protocol-first markets.

## Community

- [FIPS on Nostr](https://njump.me/npub1y0gja7r4re0wyelmvdqa03qmjs62rwvcd8szzt4nf4t2hd43969qj000ly) - Project account for releases and announcements.
- [Mailing lists](https://fips.groups.io/g/main) - Lists for announcements, users and development.
- [GitHub issues](https://github.com/jmcorgan/fips/issues) - Bug reports and feature requests.
- [Sovereign Engineering](https://sovereignengineering.io) - Builder cohorts where much FIPS work has been done.

## Related Projects

- [cjdns](https://github.com/cjdelisle/cjdns) - Encrypted IPv6 mesh, with addresses derived from public keys.
- [Nostr](https://github.com/nostr-protocol/nips) - The protocol behind FIPS identities and peer discovery.
- [Reticulum](https://github.com/markqvist/Reticulum) - Cryptography-based networking stack for low-bandwidth and radio links.
- [TollGate](https://github.com/OpenTollGate/tollgate-rs) - Pay-as-you-go network access with ecash, from a community building FIPS-capable routers.
- [Yggdrasil](https://github.com/yggdrasil-network/yggdrasil-go) - Spanning-tree-routed encrypted IPv6 overlay mesh.

## Contributing

Contributions welcome. Read the [contribution guidelines](contributing.md) first.
