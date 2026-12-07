# Qwen3.8 Flash Next P495 (Halogen) (`qwen38-flash-next-p495` v1.0.0)

Minisforum P495 AMD Strix Halo ROCm/HIP single-slot Qwen3.8 Flash Next GGUF endpoint managed via systemd.

- **Status:** `qualified-with-caveats`
- **Hardware Class:** `amd-strix-halo-192g`
- **Model:** `unsloth/Qwen3.8-Flash-Next-GGUF` @ `unverified-local-gguf`
- **Quantization / Context:** `UD-Q4_K_XL (observed local directory)` · `262144` tokens
- **Engine / Driver:** `halogen` (`linux-systemd`) · `Halogen 0.20.3`
- **Launch Flags:** `--ctx-size 262144 --parallel 1`
- **Safety Envelope:** min free memory `32 GiB`, max swap `256 MiB`, concurrency `1`, graceful drain `60s`

## Measured Evidence (2026-10-29T05:00:00Z)

- `c1_decode_tok_s`: `None`
- `c4_decode_tok_s`: `None`
- `prefill_tok_s`: `None`
- `ttft_ms`: `None`
- `startup_seconds`: `None`

## Caveats

- Upstream HuggingFace commit revision and exact token/s telemetry for 262K Halogen 0.20.3 remain to be cross-pinned.
- Bounded Oct 29 comparison observed Spark Qwen 5.22x faster on decode and 3.60x on long-prefill vs prior P495 32K profile; kept as independent fallback/capacity.
