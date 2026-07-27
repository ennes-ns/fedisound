# Fedisound

> A federated music platform where artists own their infrastructure and keep what they earn.

## The Problem

SoundCloud has bugs that have existed for 5+ years. Spotify only surfaces properly released music. Neither is built by people who seem to actually use the platform. The underground/mix scene — artists uploading WIPs, DJ mixes, live sets — has nowhere good to go.

## The Idea

A music platform with a tiered hosting model:

- **Self-hosted (95–99% revenue):** Artists serve their own audio from their own infrastructure. The platform handles discovery, metadata indexing, play counting, access control, and the social graph. Artist keeps almost everything.
- **Platform-hosted (standard cut):** Artists upload to our servers like any normal platform. Lower revenue share, but zero infrastructure effort.

Both types coexist. Listeners never know the difference — the platform is always the intermediary.

## How It Works

### Proxy architecture
All audio flows through platform-controlled proxy nodes, regardless of where it originates. Clients never communicate with artist servers directly. This means:
- Artist server IPs are never exposed to the public
- DDoS attempts hit the proxy, not the artist's origin
- We can swap or scale proxy nodes without artists needing to change anything

Practically: one or two VPS nodes with generous bandwidth (Hetzner/OVH territory — OVH preferred for DDoS mitigation). At 320kbps, 20TB gets you ~140,000 hours of listening per month. Plenty of headroom for early scale.

### Access control (signed tokens)
When a client wants to play a track, the platform issues a short-lived signed token (expires in ~30 seconds, single use). The proxy validates this token before fetching audio from the artist's origin and piping it back. This means:
- Even if a proxy URL leaked, tokens are required and rate-limited
- Scraping/leeching is effectively blocked
- Rate limiting and abuse prevention happen at the token issuance layer

### Play counting (tamper-resistant)
The client sends a `stream_started` event to the platform when playback begins — before the first byte of audio is fetched. Counting is decoupled from delivery. Artists can't inflate numbers by manipulating their server's responses, and the platform holds the authoritative count regardless of who serves the audio.

### When an artist's server is offline
The platform caches metadata only: track title, duration, waveform data, file hashes. No audio. If an artist goes offline, users see "artist server offline, check back later" rather than a silent 404. No stale audio served, no ambiguity about whether a track exists.

### Playlists and social graph
Listener playlists, likes, follows, and the social graph live centrally in the platform database (Postgres — ordered playlists are a natural relational fit). Listeners don't run any infrastructure. Federation is only for audio origin, not for listeners.

### UI transparency
Self-hosted tracks get a small indicator in the UI. Users know the artist is keeping 95%+ of that stream, and can set their expectations accordingly (slightly higher latency, possible offline periods). Framing this as a feature rather than a caveat — Bandcamp built a community identity on the same move.

## What's Different

| | Spotify | SoundCloud | Audius | Fedisound |
|---|---|---|---|---|
| Mixes / WIPs / underground | ❌ | ✅ | ✅ | ✅ |
| Artist revenue | ~15–25% | ~55% | variable | up to 99% |
| Self-hosted audio | ❌ | ❌ | sort of | ✅ |
| Practical (no blockchain) | ✅ | ✅ | ❌ | ✅ |
| Artist IPs protected | ✅ | ✅ | ❌ | ✅ |
| Product team that uses it | unclear | doubt it | ¯\_(ツ)_/¯ | the goal |

## Cost model

For self-hosted tracks, the platform isn't serving audio bytes — just proxy bandwidth and token validation. 5% of a stream comfortably covers this. For platform-hosted tracks, actual audio egress costs apply, hence the lower revenue share. The math works out: the artists who care most about revenue are also the ones reducing our costs the most.

## Status

Early idea stage. This repo exists to not lose the thread.

Next steps when we pick this up:
- [ ] Spec the self-hosted artist API (what endpoints do they need to expose, how simple can we make it?)
- [ ] Signed token design (issuance, validation, expiry, revocation)
- [ ] Metadata schema (what does the platform cache for offline artists?)
- [ ] Proxy node setup and DDoS mitigation strategy
- [ ] Prototype the federation layer

## Org

[JOGGIN-INC](https://github.com/JOGGIN-INC)
