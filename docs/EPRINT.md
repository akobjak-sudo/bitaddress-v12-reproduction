# Entropy provenance of bitaddress.org v1.2: a reproducible pool reconstruction

**IACR ePrint abstract — working draft**
**Keywords:** bitaddress.org, entropy pool, Math.random, SpiderMonkey LCG, ARC4, secp256k1, browser-based key generation

## Abstract

bitaddress.org v1.2 is a client-side Bitcoin address generator: all entropy is
gathered in the browser, mixed into a 256-byte pool, keyed into ARC4, and
reduced modulo the secp256k1 group order to yield an ECDSA private key. This
note documents the provenance of that entropy as captured in a Firefox 66
(FF6) session and reproduced in `tools/verify_composition.py`.

The pool construction is deterministic given the logged outputs:

1. **Pool initialisation.** `SecureRandom` fills `pool[256]` with 128 calls of
   `Math.floor(65536 * Math.random())`, two bytes per call. Firefox 66 uses a
   SpiderMonkey 48-bit LCG (`state = state * 0x5DEECE66D + 0xB mod 2^48`),
   seeded from `PRMJ_Now() / 1000` XORed with a pointer-derived value. The LCG
   state and its seed are not separable from output alone; only their XOR is
   determined.

2. **`seedLimit` call.** `Crypto.util.randomBytes(12)` performs 12 further
   `Math.floor(Math.random() * 256)` calls; byte `[11]` sets
   `seedLimit = 50 + byte`, and `timeout = seedLimit * 20` ms before
   `forceGenerate` runs.

Total entropy collection before mixing: **140 calls, 256 bytes**.

## Mixing map

`forceGenerate` XORs six little-endian low-32-bit fields into the pool:

| Offset | Field | Origin |
|--------|-------|--------|
| 0–3 | `T_init` | `seedTime()` during pool initialisation |
| 4–7 | `screenX` | `window.screenX` |
| 8–11 | `screenY` | `window.screenY` |
| 12–15 | `T_fg` | `seedTime()` in `forceGenerate` |
| 16–19 | `T_seed` | `seedTime()` in `seed()` |
| 20–23 | `T_gen` | `seedTime()` in `getByte()` |

Bytes 24–255 receive no further mixing. The pre-XOR base is reconstructed
directly from logged `Math.random` outputs, so the map is readable from a
capture without knowing any timestamp or assuming an LCG model
(`docs/POOL_MAP.md`).

## Key extraction

After mixing, the pool keys ARC4:

- `sr.init(sr.pool)` — KSA over all 256 bytes
- 33 bytes of PRGA output
- Private key = bytes `[1:33]` big-endian, mapped into the scalar range as
  `key = (raw mod (N - 1)) + 1`, where `N` is the secp256k1 order. Byte 0 is
  discarded.

The published capture reproduces the WIF shown by the page:
`5K43wan1bVeTyZCrAqBeztJfqD2otiGJR5QAohYy6iuRBjeRQRd`
→ `a2f369efbebdf8d21e1f5eb89fc84fd312bef406cec9bb31de741dbc32c7331b`.

## Scope and limitations

The Bulk Wallet path uses a different map (four XOR fields; `T_gen` is the
click timestamp, a free parameter not derivable from the seed) and is out of
scope. Because `ms` and `P` of the SpiderMonkey seed collapse into one XOR,
`delta = T_init - ms` is bounded but not fixed; see `docs/FINDINGS.md`.

The reconstruction is capture-based: every constant is read from
`bitaddress.org.html` commit `132f70cd457fe1865316a57d7bc9f5d166fc2e33` and
confirmed against the live Firefox 66 capture (`capture/ff6_win7_bitaddress_v12.json`).