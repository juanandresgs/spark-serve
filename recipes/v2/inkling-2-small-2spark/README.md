# Inkling 2 Small TP2 (`inkling-2-small-2spark` v1.0.0)

Pinned two-Spark EXL3 2.55bpw tensor-parallel serving configuration with FLASH vision, tool calling, and reasoning support.

- **Status:** `qualified-with-caveats`
- **Hardware Class:** `dgx-spark-gb10-tp2`
- **Model:** `Evanguo12/Inkling-2-Small-EXL3-2.55bpw-2Spark` @ `70442b516538ea1911cded1c796e876ff41334d5`
- **Quantization / Context:** `EXL3 2.55bpw MIXK exact retained rank tensors` · `849960` tokens
- **Engine / Driver:** `exllamav3` (`spark-docker`) · `sha256:3b0a5c3aa754aff7c86bc0ced07cb064ebce1048f6c12d717e2fa55766276521`
- **Launch Flags:** `--tp 2 --native-context 850000 --public-context 849960 --shared-kv 850048 --slots 4`
- **Safety Envelope:** min free memory `100 GiB`, max swap `0 MiB`, concurrency `4`, graceful drain `60s`

## Measured Evidence (2026-11-28T11:26:00Z)

- `c1_decode_tok_s`: `41.4`
- `c4_decode_tok_s`: `76.291`
- `prefill_tok_s`: `None`
- `ttft_ms`: `None`
- `startup_seconds`: `None`

## Caveats

- Measured c1 (41.400 code / 27.459 prose tok/s) and c4 (76.291 code / 62.603 prose tok/s) are capped generation rates including reasoning.
- Configured slots share the 850,048-token physical KV pool; FLASH vision supports PNG/JPEG up to 1024px per edge.
