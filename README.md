# bitaddress.org v1.2 - Independent Entropy Reproduction

This repository is a defensive research artifact. It contains no address-search tooling and no target lists.

End-to-end reproduction of the Randstorm-class entropy failure in
bitaddress.org v1.2 (commit `132f70cd`) under Firefox 6, verified against
three independent live browser captures.

**This is a reproduction, not a discovery.** Randstorm was disclosed by
Unciphered in 2023. The contribution here is a byte-exact, independently
verified model of the mechanism, plus the instrumentation methodology
that produced it.

**This repository contains no address-search tooling.** There is no
target list, no filter over third-party addresses, and no key
recovery against addresses the author does not own. See Scope below.

## Quick start

    python3 verify_composition.py

Python 3 standard library only. No GPU, no network, no dependencies.
Expected result:

    [0] Capture gate            all OK
    [1] seed48 = 1795725348970  stream 140/140 OK
    [2] T_init = 1795725350048  seedLimit 270  jitter 51 ms
    [3] pool consistency (algebraic): 256/256
    [4] key: PASS
    [5] addr: PASS
    [6] Negative test (T_init + 1 ms): key differs OK, addr differs OK
    RESULT: COMPOSITION PASS

Run on all three captures:

    python3 verify_composition.py capture/ff6_win7_bitaddress_v12.json
    python3 verify_composition.py capture/ff6_win_bitaddress_v12_capture2.json
    python3 verify_composition.py capture/ff6_win_bitaddress_v12_capture3.json

## What is verified

| Component | Method | Result |
|---|---|---|
| SpiderMonkey LCG-48 state recovery | 140 logged Math.random values from live FF6 | 140/140 exact (3 sessions) |
| SecureRandom pool reconstruction | 232 bytes from mr + 20 bytes from hooks + 4 bytes unique of 9 | 256/256 (3 sessions) |
| seedLimit = 50 + floor(256 * mr[139]) | source + capture | 270/164/176 (varies by session) |
| ARC4 KSA -> 33 bytes -> [1:33] -> +1 mod (N-1) | against WIF displayed by the page | exact key match (3 sessions) |
| secp256k1 -> HASH160 -> Base58Check | against address displayed by the page | exact address match (3 sessions) |
| Negative test: T_init + 1 ms | shift T_init, recompute key and address | different key and address (3 sessions) |

Details: `docs/POOL_MAP.md`, `docs/FINDINGS.md`.

## Pool consistency breakdown

The 256-byte pool is reconstructed as:

- **pool[24:256]** (232 bytes): predicted from the Math.random stream alone. Zero free parameters.
- **pool[4:24]** (20 bytes): cross-checked against hook-recorded values (screenX, screenY, st[0..2]).
- **pool[0:4]** (4 bytes): T_init, unique candidate in a 9-value window (±4 ms around t_after_sr).

This is not algebraic tautology: 252 of 256 bytes are predicted independently of the captured pool.

## What is NOT verified

Stated plainly, because overclaiming is how this class of research loses credibility.

- **ms and P are not separable.** The stream determines only `seed48 = ms ^ P`. The context-creation timestamp and the pointer XOR cannot be recovered individually from output alone. Consequently `delta = T_init - ms` is bounded, not pinned.
- **The sign of (T_init - seed48) is not stable.** Observed as +1078, -948, and -1018 ms across three sessions. It is a session property, not a model constant.
- **The XOR-mask band P in 0x1000-0x10D6 is retracted.** The second and third captures require bit12(P) = 0 under the P < 2^13 assumption. The published band lies entirely outside the admissible set for those sessions. See `docs/FINDINGS.md` for derivation.
- **Environment parameters are session properties, not model constants.** screenX, screenY, timer jitter and delta were measured on one machine (Win7, FF6). They do not transfer. Three such errors were made and documented in `docs/FINDINGS.md`.
- **Other browsers.** A Firefox 149 capture confirmed the pool map and key derivation, but FF149's Math.random is not LCG-48 - zero LCG candidates from the logged stream. The LCG layer is FF6-specific.
- **Other PRNG families.** MWC1616/MSVCRT and glibc LCG models exist as synthetic selftests only. No historical target was identified. Claims of multi-browser verification made in earlier correspondence are withdrawn pending published artifacts.
- **Bulk Wallet path.** It uses a different pool map (four XOR fields, not six) and a click timestamp that is not derivable from the seed. Out of scope here.

## Three independent captures

| Parameter | Capture 1 | Capture 2 | Capture 3 |
|---|---|---|---|
| seed48 | 1795725348970 | 1796194496012 | 1796196765675 |
| T_init | 1795725350048 | 1796194495064 | 1796196764657 |
| T_init - seed48 | +1078 ms | -948 ms | -1018 ms |
| T_init - t_after_sr | -1 ms | 0 ms | 0 ms |
| seedLimit | 270 | 164 | 176 |
| timeout | 5400 ms | 3280 ms | 3520 ms |
| jitter | 51 ms | 20 ms | 17 ms |
| stream | 140/140 | 140/140 | 140/140 |
| key+addr vs page | PASS | PASS | PASS |
| addr | 17QGPY8Q... | 1FMzjcAB... | 1GnEqZKj... |

All three captures are independent: different seed48, different T_init, different key, different address. The model is validated on three sessions, not fitted to one.

## Scope

In scope:

- Reproducing a known vulnerability class on a wallet the researcher generates themselves
- Documenting the mechanism and its parameters
- Instrumentation methodology for entropy provenance research

Out of scope, not present in this repository, and not planned:

- Searching public address space for private keys
- Recovery against addresses not owned by the researcher
- Ingestion of funded historical address sets

## Repository contents

    verify_composition.py                              self-contained verification
    capture/ff6_win7_bitaddress_v12.json               raw capture 1, ground truth
    capture/ff6_win_bitaddress_v12_capture2.json       raw capture 2, independent
    capture/ff6_win_bitaddress_v12_capture3.json       raw capture 3, independent
    tools/inject.py                                    passive instrumentation generator
    docs/POOL_MAP.md                                   source-derived pool layout
    docs/FINDINGS.md                                   measurements, limits, retractions
    docs/CAPTURE_PROTOCOL.md                           how to reproduce the capture

## Test vector warning

All three captures contain private keys. They are throwaway research wallets generated in controlled Firefox 6 sessions for this experiment. They have never been funded and must never be funded. They are published solely so the reproduction can be independently checked.

Do not send funds to:
- `17QGPY8QNrpyNJVTT4ptKwZrVGkxD99odz` (capture 1)
- `1FMzjcABo43u35QnsxED92wMypoZ52Dc5r` (capture 2)
- `1GnEqZKjMZcp3pTDGkzviUKdZrA77FD9Fz` (capture 3)

## Source reference

bitaddress.org v1.2, commit `132f70cd457fe1865316a57d7bc9f5d166fc2e33`:

    seedLimit: (function () {
        var num = Crypto.util.randomBytes(12)[11];
        return 50 + Math.floor(num);
    })(),
    ...
    setTimeout(ninja.wallets.singlewallet.forceGenerate, ninja.seedLimit * 20);

`140 = 128 + 12`: 128 calls fill the 256-byte pool two bytes at a time, 12 calls feed `randomBytes(12)`.

## Related work

- Randstorm - Unciphered, 2023
- Milk Sad, CVE-2023-39910 - libbitcoin Explorer
- CVE-2026-71851 - CryptoJS WordArray.random(), Coinspect "Ill Bloom"
- Coldcard firmware 4.0.1 entropy fallback, exploited July 2026

The last two share the root cause reproduced here: silent fallback from a CSPRNG to a weak software PRNG, with no signal to user or developer.

## License

Apache-2.0. See LICENSE.
