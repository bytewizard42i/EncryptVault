# What the 2026 SLAM architecture inherits from EncryptVault — and what it replaces

> Written Nov 26 2026, during the CryptoSure SLAM design session, when
> today's "sliding seed + soul-bound salt" exploration turned out to be a
> rediscovery of this repo's founding ideas. This document is the bridge in
> the EncryptVault → future direction. The companion document in the other
> direction is `CryptoSure_pro_app_private/docs/02-product/SLAM_PROTOCOL.md`.

## The lineage, honestly traced

| Year | Artifact | Idea |
|---|---|---|
| 2022 | **EncryptVault** | Seed phrases are unmanageable; split them. Shamir m-of-n social recovery, hardware-backed device, NAS backups |
| 2023 | **DeltaKey** (Δ — the triangle) | Key estate planning exploration, precursor to LegacyKey |
| 2026 Jul | **LegacyKey** | Dead-man's switch estate release, ZK heir proofs, m-of-n, on Midnight |
| 2026 Nov | **CryptoSure SLAM design** | Velocity caps, panic slam, split keys with device-bound salt, pre-committed rotation secret — all requiring the contract layer |

The "Soul-Token" concept this repo contributed to DIDz is the direct
ancestor of what the SLAM design calls the "soul-bound salt" — the secret
that stays with the person (device/enclave/biometric) so that a stolen
seed alone is worthless. Same soul, better body.

## What the new architecture INHERITS (still right in 2026)

1. **Shamir m-of-n splitting** — the correct primitive then, the correct
   primitive now. Refined to 2-of-3 (user backup / device salt / guardian
   share): lose any one, still whole; theft of any one, yields nothing.
2. **Hardware anchoring** — the proprietary-device instinct was right; it
   survives as the secure-enclave/hardware-key home of the salt share.
3. **Social recovery via guardians** — now implemented for real in the
   TestTown corporate multisig pool and the MultiSigTreasury contract.
4. **"Never trust a third party, but never be alone either"** — the design
   posture that made EncryptVault neither a custodial service nor a
   paper-backup ritual.

## What the new architecture REPLACES (the 2022 design's limits)

1. **The vault encrypts at rest; the contract layer enforces in motion.**
   EncryptVault protected storage. It could do nothing about USE — once
   keys are in a hot wallet, theft is instant and total. The SLAM design's
   foundational requirement is funds behind a contract, so rules bind at
   spend time: velocity caps, epoch keys, slam freeze. This is the single
   biggest delta and the reason the 2026 design can be an insurance
   primitive while the 2022 design could only be a storage product.
2. **Reassembly → never-reconstruct.** The 2022 design reassembled the
   seed for recovery. The 2026 refinement: threshold signatures — the key
   never exists whole anywhere, ever, not even at signing time.
3. **Static keys → epoch keys.** The sliding-seed idea: the contract only
   accepts the current epoch's key, so stolen key material expires. In
   2022 there was no chain primitive that could enforce this; on Midnight
   there is.
4. **Breach recovery continuity.** EncryptVault recovered KEYS. The SLAM
   migration-continuity design recovers HISTORY — tenure, control credit,
   coverage — even after a breach, via the pre-committed rotation secret
   that lives separately from daily keys. New problem, unsolved in 2022,
   because it only arises when keys carry reputation.

## What this repo should NOT pretend to be

EncryptVault's python utility (v2-H4) is a storage tool, not the SLAM
architecture, and this document does not retrofit it into one. If
EncryptVault is ever productized now, the honest framing is: the encrypted
vault for the USER-BACKUP SHARE of a 2-of-3 split, inside the wider
contract-layer architecture — not a standalone answer, and not obsolete:
the problem it solves (where does the backup share live?) is real and
unsolved in the new design until EncryptVault fills it.

## Stale-pointers note

The README's "Future: integration with Midnight Network" line is no
longer a generic aspiration — the concrete shape of that integration is
this document plus SLAM_PROTOCOL.md. Updated in place Nov 26 2026.

## Update — same day, evening: the design matured past this document's first version

Two additions landed in the canonical spec
(`CryptoSure_pro_app_private/docs/02-product/SLAM_PROTOCOL.md`)
after this bridge was written. Recording them here so EncryptVault's copy
of the picture is current:

1. **The key-management half is now specified.** Split shares (user backup /
   device salt / guardian, 2-of-3), ideally never reconstructed even at
   signing time (threshold/MPC). The sliding of keys is enforced at the
   CONTRACT layer (epoch keys), so the shares themselves stay static —
   which means EncryptVault's job is even simpler than feared: it stores a
   static share well. No ratchet state, no synchronization burden. This
   repo's storage problem is exactly the storage problem it always was;
   the architecture around it got better, not more demanding.
2. **The escalation ladder.** Velocity caps that, when hit, demand additional
   co-signatures — and silence past the window escalates automatically to
   hardened lockdown. Relevance here: the guardian share in EncryptVault's
   2-of-3 scheme and the co-signer in the ladder can be the SAME party and
   the SAME machinery. One recovery/escalation infrastructure serves both
   the key-splitting design and the valve design. If EncryptVault is ever
   productized inside this architecture, that shared guardian role is its
   natural home — not just passive share storage but the availability
   layer the ladder depends on.
