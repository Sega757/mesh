# mesh threat model

> **Status: draft.** This comes out of the [threat model discussion](https://github.com/codehubbers/mesh/discussions/4) and will change as the design settles. If something here is wrong or missing, comment on the PR or in that thread.

This document says what mesh protects, against whom, what it does **not** protect, and which design decision does the protecting. Every promise points to a mechanism, and every gap points to a known open problem. If a row has no mechanism, it's a wish, not a promise.

## Assumptions

Everything below rests on these. If one breaks, the guarantees that depend on it break too.

1. **There is at least one honest path between any two nodes.** We don't assume most relays are honest, only that an attacker can't control every possible route.
2. **The crypto primitives hold.** Curve25519, ChaCha20-Poly1305 and BLAKE2s, via the Noise framework.
3. **Your own device isn't compromised.** mesh can't protect you from malware on your machine or someone holding your unlocked laptop.
4. **Relays are untrusted by default.** A relay is treated like an ISP: it can see that traffic exists, and nothing more.

## Adversaries

| ID | Who | What they can do |
| --- | --- | --- |
| A1 | Hostile local network (café Wi-Fi, office LAN) | Watch, drop, delay and inject packets on your link |
| A2 | ISP or national network operator | Everything A1 can, for a whole country's traffic, plus blocking protocols (UDP, known ports) |
| A3 | Malicious relay or node inside mesh | Log what passes through it, drop or delay traffic, lie about routes |
| A4 | Sybil operator | Run many cheap nodes to surround a target or a part of the network |
| A5 | Global passive observer (state level) | Watch many links at once and correlate timing and volume |
| A6 | Someone who steals a device or key | Use your long-term key from the moment they get it |

## What we protect

**Status:** **v0** means in the first prototype. **Planned** means designed in, but built later. **Open** means we don't have an answer yet.

| What we protect | Against | Not protected | Mechanism | Status |
| --- | --- | --- | --- | --- |
| Content of your traffic (confidentiality and integrity) | A1, A2, A3, A4 | Nothing at this layer, if the assumptions hold | Noise handshake (IK when you know the peer's key, XX when you don't), ChaCha20-Poly1305, a single fixed cipher suite with no negotiation | v0 |
| Who you're talking to really is them | A1, A2, A3 | Losing your key means losing your identity; there's no recovery | Identity = public key. Names map to keys through signed records | v0 |
| Past traffic after a key is stolen | A6 | Traffic sent while the attacker holds the key | Automatic rekeying on a timer and a message count (forward secrecy), not opt-in | v0 |
| Packet length | A1, A2, A3 | Timing and total volume | Fixed-size cells. The cell size is a versioned protocol parameter, not a hardcoded constant | v0 (padding only) |
| Being probed or scanned | A1, A2 | Traffic fingerprinting can still reveal that a host runs mesh | Nodes stay silent to unauthenticated packets | v0 |
| Names pointing to the right key | A3, A4 | There is no global, human-readable namespace in v0 | Petnames (your own address book), using GNS-style signed name→key records so a real naming layer can come later without a flag day | v0 |
| Reaching peers behind NAT | Operational | Relays still see timing and volume | UDP hole punching through any node acting as rendezvous, relay fallback, reachability check (AutoNAT-style). Relays are untrusted | v0 |
| Who talks to whom, hidden from relays | A3 | Your first hop sees your IP address | Layered encryption, so each relay only learns the hop before and after it | Planned |
| Who talks to whom, hidden from network observers | A2, A5 | Timing correlation by a global observer | Cover traffic and dummy packets. The wire format leaves room for them, but they're off by default | Planned |
| Getting through networks that block UDP | A2 | v0 only speaks UDP | Pluggable transport layer; a second transport that looks like HTTPS ([#5](https://github.com/codehubbers/mesh/discussions/5)) | Planned |
| Not being surrounded by attacker nodes | A4 | Not promised in v0 | Invite-based trust as policy, not protocol; sticky entry guards designed into the protocol; showing each node how diverse its paths really are | Partial |
| The invite (voucher) graph | A2, A3, A5 | Open | Treat it as sensitive data: not public, encrypted at rest, synced only to those who need it | Open |

## Non-goals for v0

These are as binding as the promises above. We'd rather say "no" clearly than promise something that only works sometimes, because people plan around what we promise.

- **Hiding that you run mesh at all.** v0 traffic can be fingerprinted.
- **Resisting timing correlation by a global observer (A5).** The wire format is ready for it, but v0 doesn't defend against it.
- **Sybil resistance.** v0 relies on invites in a small community. We don't claim it holds at public-network scale.
- **Plausible deniability.** Deniability that only works sometimes is worse than none.
- **Protecting a compromised device.** See assumption 3.

## Open questions

- Exact cell size. It's versioned, but we still need a first number ([#4](https://github.com/codehubbers/mesh/discussions/4)).
- QUIC or our own framing over UDP, and how a Noise handshake fits with it ([#5](https://github.com/codehubbers/mesh/discussions/5)).
- How bootstrap works without a hardcoded list that someone controls, for example signed bootstrap lists you import from someone you trust ([#3](https://github.com/codehubbers/mesh/discussions/3)).
- How sticky guards behave while the network is still small and a few people run most nodes.
- Key backup and rotation that regular people will actually use, since a lost key is a lost identity.
