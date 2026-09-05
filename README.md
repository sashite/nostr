# Sashité NIPs

Nostr protocol extensions for playing turn-based abstract strategy board games
of the chess family: every act of a game — the challenge, the pairing, each
move, the verdict, the rating, even a composed puzzle — is a signed, public,
relay-distributed event. No proprietary server holds the game: any client can
replay a session from public events alone and reach the same board, the same
clocks, and the same result.

This repository is the **canonical source** of the Sashité NIPs, and the place
to discuss them — issues and pull requests welcome. It follows the layout of
[nostr-protocol/nips](https://github.com/nostr-protocol/nips): one standalone,
deployment-neutral markdown document per NIP, under [`nips/`](nips/).

Rendered pages: **<https://sashite.dev/nostr/>** · Reference deployment:
[Sanki](https://sanki.app/) by [Sashité](https://sashite.com/), with
open-source reference implementations of every role the protocol names
(client, matchmaker, rater and timestamper bots, timing-relay policy).
The suite designates **no arbiter**: every session names its rule system by
digest, the players themselves found and conclude the session, and every
verdict is verified under that rule system rather than believed.

## Suite kinds

The session lifecycle for chess-family games — rule systems, challenges and
matchmaking, sessions, plies, conclusions, rematches, challenge policies, moods,
and composed puzzles.

| Kind | NIP |
|------|-----|
| `3417` | [Rule System](nips/3417-rule-system.md) |
| `3418` | [Open Challenge](nips/3418-open-challenge.md) |
| `3419` | [Pairing](nips/3419-pairing.md) |
| `3420` | [Direct Challenge](nips/3420-direct-challenge.md) |
| `3422` | [Game Session](nips/3422-game-session.md) |
| `3423` | [Ply](nips/3423-ply.md) |
| `3425` | [Conclusion](nips/3425-conclusion.md) |
| `3440` | [Composition](nips/3440-composition.md) |
| `3441` | [Validation](nips/3441-validation.md) |
| `30420` | [Challenge Policy](nips/30420-challenge-policy.md) |
| `30422` | [Mood](nips/30422-mood.md) |

## Retired kinds

Kept as published for the record; not normative, never reused.

| Kind | NIP | Replaced by |
|------|-----|-------------|
| `3421` | [Accepted Challenge](nips/3421-accepted-challenge.md) | the Game Session (`3422`), which the challenged player publishes to accept |
| `3424` | [Adjudication Request](nips/3424-adjudication-request.md) | the Conclusion (`3425`), whose own timing is the cutoff |
| `3430` | [Rematch Offer](nips/3430-rematch-offer.md) | a Direct Challenge (`3420`) carrying `rematch_of` / `concluded_by` |

## Generic NIPs

Timing and rating primitives the suite consumes but that are useful to any
Nostr application needing a trustworthy timestamp or a signed rating —
candidates for upstream submission.

| Kind | NIP |
|------|-----|
| `3410` | [Event Timestamp Attestations](nips/event-timestamp-attestation.md) |
| `3426` | [Elo Rating Attestation](nips/3426-elo-rating-attestation.md) |
| `3427` | [Glicko-2 Rating Attestation](nips/3427-glicko2-rating-attestation.md) |
| `—` | [Canonical Timing](nips/canonical-timing.md) |
| `—` | [Self-Timed Timing Relay](nips/self-timed-timing-relay.md) |

## Registry

[`registry.json`](registry.json) is the machine-readable registry of the
suite's kinds, markers, and shared constants — the single source of truth the
reference implementations are kept in step with.

## Status

The suite runs in production on the reference deployment; the documents are
**drafts** in the NIP sense — feedback may still reshape them. French courtesy
translations of selected NIPs exist outside this repository; only the English
documents here are canonical.

## License

All NIPs in this repository are **public domain**, like
[the Nostr NIPs themselves](https://github.com/nostr-protocol/nips).
