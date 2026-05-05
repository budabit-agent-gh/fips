# Nostr Event Reference

The Nostr-protocol surface FIPS uses for discovery and signaling. For
the design of the discovery runtime and the rationale behind these
event shapes, see
[../design/fips-nostr-discovery.md](../design/fips-nostr-discovery.md).
For operator activation recipes, see
[../how-to/enable-nostr-discovery.md](../how-to/enable-nostr-discovery.md).

FIPS uses three Nostr event kinds:

| Kind | Name | Encryption | Storage | Purpose |
| ---- | ---- | ---------- | ------- | ------- |
| 37195 | Overlay advert | None (signed only) | Replaceable | Publish reachable transport endpoints |
| 21059 | Traversal signaling | NIP-44 inside NIP-59 gift wrap | Ephemeral | Carry `TraversalOffer`/`TraversalAnswer` payloads |
| 10050 | NIP-17 inbox relay list | None (signed only) | Replaceable | Tell dialers where to publish offers |

All three are signed with the node's FIPS identity key (the same
secp256k1 keypair Nostr uses); there is no separate Nostr key.

## Kind 37195 — Overlay Advert

A parameterized replaceable event in the application-defined
replaceable range `30000–39999` (the digits visually spell `FIPS`:
7=F, 1=I, 9=P, 5=S). Each node has a single in-place-updatable advert
under its identity.

### Tags

- `d` — set to the `app` value (default `fips-overlay-v1`). Together
  with `pubkey`, this identifies the unique replaceable event slot.
- `expiration` — NIP-40 expiration timestamp set to now +
  `node.discovery.nostr.advert_ttl_secs` (default 3600 seconds).
  Conforming relays stop serving the event after this time.

### Content

The event content is a JSON document shaped as `OverlayAdvert`:

```json
{
  "identifier": "fips-overlay-v1",
  "version": 1,
  "endpoints": [
    {"transport": "udp", "addr": "203.0.113.45:2121"},
    {"transport": "tor", "addr": "xxxxx.onion:8443"},
    {"transport": "udp", "addr": "nat"}
  ],
  "signalRelays": ["wss://relay.damus.io", "wss://nos.lol"],
  "stunServers": ["stun:stun.l.google.com:19302"]
}
```

Field semantics:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `identifier` | string | Application namespace; must match the `d` tag. |
| `version` | integer | Advert schema version (currently 1). |
| `endpoints` | array | List of transport endpoints. Each is `{transport, addr}` where `transport` is `"udp"`, `"tcp"`, or `"tor"`, and `addr` is `"host:port"`, `".onion:port"`, or the literal `"nat"` (for UDP NAT-punch). |
| `signalRelays` | array? | Optional. Relays the publisher prefers for offer/answer signaling. Present only when at least one endpoint is `udp:nat`. |
| `stunServers` | array? | Optional. STUN servers the publisher uses for reflexive discovery. Present only when at least one endpoint is `udp:nat`. Informational — peers do not use these to choose their own STUN targets. |

### Signature scope

The Nostr event signature covers the standard Nostr event ID
(serialized `[0, pubkey, created_at, kind, tags, content]`), so the
content JSON, tags, kind, and timestamp are all bound to the signing
identity.

### Replacement and deletion

Because kind 37195 is replaceable, publishing a new advert replaces
the prior one in the same `(pubkey, d-tag)` slot. To withdraw an
advert without publishing a successor, the node publishes a NIP-9
kind 5 delete event referencing the prior advert.

## Kind 21059 — Traversal Signaling

An ephemeral event (kinds in the 20000–29999 range are not stored by
conforming relays). Used to deliver gift-wrapped, NIP-44-encrypted
`TraversalOffer` and `TraversalAnswer` payloads between dialer and
responder during a UDP NAT hole-punch.

### Encryption envelope

The wire shape is the standard NIP-59 gift wrap:

1. **Rumor** — the unsigned `TraversalOffer`/`TraversalAnswer`
   payload (JSON), authored by the actual sender's identity.
2. **Seal** — a kind 13 event whose content is the rumor
   NIP-44-encrypted to the recipient's pubkey, signed by the sender.
3. **Gift wrap** — a kind 21059 event whose content is the seal
   NIP-44-encrypted to the recipient under an ephemeral key, signed
   by that ephemeral key. The outer `pubkey` of the kind 21059 event
   is the ephemeral identity, not the sender's real identity.

Only the intended recipient can decrypt the wrap to recover the seal,
and only the recipient can decrypt the seal to recover the rumor.

### Wrapped payloads

The `TraversalOffer` carries:

- `sessionId` — unique identifier correlating offer and answer.
- `nonce` — random per-offer value.
- Reflexive address (host:port) observed via STUN, if STUN succeeded.
- Local (private) addresses, when `share_local_candidates` is
  enabled.
- The STUN server actually used (informational).
- `expiresAt` — now + `signal_ttl_secs`.

The `TraversalAnswer` echoes `sessionId` and carries:

- The responder's reflexive address and (optional) local addresses.
- A `PunchHint { startAtMs, intervalMs, durationMs }` telling both
  sides when to begin probing and how aggressively.
- An `accepted` flag plus optional `reason` string when the responder
  has no usable addresses.

### Relay selection

Dialer publishes offers to the recipient's NIP-17 inbox relays (kind
10050) when available; otherwise to the local
`node.discovery.nostr.dm_relays` list. The responder publishes the
answer back through the same relay channel.

## Kind 10050 — NIP-17 Inbox Relay List

A standard NIP-17 event used by FIPS to advertise which relays this
node prefers for receiving direct-message-style signaling — for FIPS,
the gift-wrapped traversal offers (kind 21059).

This is **NIP-17** (`kind 10050`, inbox relays for DM delivery), not
NIP-65 (`kind 10002`, general read/write relay list). The two serve
different purposes:

- Kind 10002 (NIP-65) — general read/write relays for ordinary event
  publication and subscription.
- Kind 10050 (NIP-17) — relays the recipient prefers for receiving
  DM-shaped (NIP-59 wrapped) events.

FIPS publishes its own kind 10050 on startup so dialers can discover
where to send traversal offers. When dialing a peer, FIPS first
fetches the peer's kind 10050 from the peer's `advert_relays`; on
fetch failure it falls back to the local `dm_relays` list.

### Tags

Standard NIP-17 form: each relay is encoded as a `relay` tag whose
single value is the relay URL.

```text
["relay", "wss://relay.damus.io"]
["relay", "wss://nos.lol"]
```

### Content

Empty per NIP-17.

## See also

- [../design/fips-nostr-discovery.md](../design/fips-nostr-discovery.md)
  — discovery runtime design and the five activation scenarios
- [../how-to/enable-nostr-discovery.md](../how-to/enable-nostr-discovery.md)
  — operator recipes
- [../proposals/nostr-udp-hole-punch-protocol.md](../proposals/nostr-udp-hole-punch-protocol.md)
  — protocol-level reference for event tags, NIP usage, and the
  on-the-wire offer/answer schema
- [security.md](security.md) — how the FIPS identity key signs both
  adverts and Noise handshakes
