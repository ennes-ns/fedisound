# Fedisound

> A federated music platform where artists own their infrastructure and keep what they earn.

## The Problem

SoundCloud has bugs that have existed for 5+ years. Spotify only surfaces properly released music. Neither is built by people who seem to actually use the platform. The underground/mix scene — artists uploading WIPs, DJ mixes, live sets — has nowhere good to go.

## The Idea

A music platform with a tiered hosting model:

- **Self-hosted (99% revenue):** Artists serve their own audio. The platform handles discovery, metadata indexing, play counting, and social graph. Artist keeps almost everything.
- **Platform-hosted (standard cut):** Artists upload to our servers like any normal platform. Lower revenue share, but zero infrastructure effort.

Both types coexist. The platform acts as a proxy and integrity layer — not a CDN for everyone.

## How It Works

### Audio serving
- Self-hosted artists expose a simple endpoint that serves their audio files.
- The platform validates files on registration (hash, format, basic virus scan).
- The client fetches audio directly from the artist's server for self-hosted tracks.
- For platform-hosted tracks, audio comes from our object storage as normal.

### Play counting (tamper-resistant)
The client sends a `stream_started` event to the platform when playback begins — before the first byte of audio is fetched. This decouples counting from delivery. Artists can't inflate their own numbers by manipulating their server's response.

### When an artist's server is offline
The platform caches metadata only: track title, duration, waveform data, file hashes. No audio. If a self-hosted artist goes offline, users see a clear "artist server offline, check back later" message rather than a silent 404. No stale audio served, no confusion about whether the track exists.

### Federation / discovery
The platform indexes all tracks (self-hosted and platform-hosted) and provides discovery, search, playlists, likes, follows, and the social graph. Federation is practical, not blockchain-brained — no crypto wallets, no nodes, just HTTP.

## What's Different

| | Spotify | SoundCloud | Audius | Fedisound |
|---|---|---|---|---|
| Mixes / WIPs / underground | ❌ | ✅ | ✅ | ✅ |
| Artist revenue | ~15–25% | ~55% | variable | up to 99% |
| Self-hosted audio | ❌ | ❌ | sort of | ✅ |
| Practical (no blockchain) | ✅ | ✅ | ❌ | ✅ |
| Product team that uses it | unclear | doubt it | ¯\_(ツ)_/¯ | the goal |

## Status

Early idea stage. This repo exists to not lose the thread.

Next steps when we pick this up:
- [ ] Spec the self-hosted artist API (what endpoints do they need to expose?)
- [ ] Play count integrity design
- [ ] Metadata schema (what does the platform cache for offline artists?)
- [ ] Prototype the federation layer

## Org

[JOGGIN-INC](https://github.com/JOGGIN-INC)
