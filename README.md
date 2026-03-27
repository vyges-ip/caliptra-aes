# Caliptra AES

AES-128/192/256 cryptographic accelerator from the [CHIPS Alliance Caliptra Root of Trust](https://github.com/chipsalliance/caliptra-rtl).

## Features

- **Key sizes**: AES-128, AES-192 (optional), AES-256
- **Cipher modes**: ECB, CBC, CFB-128, OFB, CTR, GCM (authenticated encryption)
- **Side-channel resistance**: First-order Domain-Oriented Masking (DOM) S-Box, sparse FSM encoding, shadowed registers
- **Key management**: Software-loaded or sideloaded from Key Manager (keymgr_key_i)
- **Entropy**: EDN (Entropy Distribution Network) interface for PRNG reseeding
- **Bus**: Caliptra TL-UL slave (32-bit)
- **Alerts**: Fatal fault and recoverable control update error
- **GCM**: GHASH hardware acceleration with context save/restore
- **Latency**: 12/14/16 cycles (unmasked) or 56/66/72 cycles (DOM) per 128-bit block for AES-128/192/256

## Architecture

```
aes (top-level)
├── aes_core (cipher orchestration)
│   ├── aes_cipher_core (AES state machine + transformations)
│   │   ├── aes_sub_bytes (16 parallel S-Boxes)
│   │   ├── aes_shift_rows
│   │   ├── aes_mix_columns
│   │   └── aes_key_expand (on-the-fly key schedule)
│   ├── aes_control (input/output register management)
│   ├── aes_ctr (counter mode increment)
│   └── aes_ghash (GCM GHASH multiplication)
├── aes_prng_masking (Trivium-based PRNG for masks)
├── aes_prng_clearing (LFSR-based PRNG for clearing)
├── aes_reg_top (TL-UL register interface)
└── aes_clp_wrapper (Caliptra integration)
```

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `AES192Enable` | 1 | Enable AES-192 support |
| `AESGCMEnable` | 1 | Enable GCM mode with GHASH |
| `SecMasking` | 1 | Enable first-order DOM masking |
| `SecSBoxImpl` | DOM | S-Box variant: LUT, Canright, CanrightMasked, DOM |
| `SecStartTriggerDelay` | 0 | SCA measurement trigger delay |

## Upstream

Extracted from [chipsalliance/caliptra-rtl](https://github.com/chipsalliance/caliptra-rtl) `src/aes`. See `upstream.yaml` for commit tracking.

## License

Apache-2.0 — see [LICENSE](LICENSE).
