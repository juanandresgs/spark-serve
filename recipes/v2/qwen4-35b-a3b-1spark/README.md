# Qwen4 35B A3B GGUF Q4_K_M (`qwen4-35b-a3b-1spark` v1.0.0)

Single-Spark llama.cpp Qwen4-35B-A3B UD-Q4_K_M two-shard GGUF with full native 1,048,576-token single-slot context.

- **Status:** `qualified-with-caveats`
- **Hardware Class:** `dgx-spark-gb10-1x`
- **Model:** `unsloth/Qwen4-35B-A3B-GGUF` @ `85a51187d937d87d799be9a10fa30732ee31432c`
- **Quantization / Context:** `UD-Q4_K_M two-shard GGUF` · `1048576` tokens
- **Engine / Driver:** `llama.cpp` (`spark-docker`) · `ghcr.io/ggml-org/llama.cpp@sha256:02422a688ed94a23387a45b4f9942b5b07c0c4f2ec7ef7e186cd29f5e1474d96`
- **Launch Flags:** `--ctx-size 1048576 --n-gpu-layers 99 --parallel 1 --flash-attn on --fit off --jinja`
- **Safety Envelope:** min free memory `75 GiB`, max swap `0 MiB`, concurrency `1`, graceful drain `30s`

## Measured Evidence (2026-12-05T00:13:00Z)

- `c1_decode_tok_s`: `53.05`
- `c4_decode_tok_s`: `128.58`
- `prefill_tok_s`: `1942.62`
- `ttft_ms`: `None`
- `startup_seconds`: `55.115`

## Caveats

- Matched coding baseline c1=50.42 / c4=128.58; 692-tok no-thinking sequence measured 53.05 tok/s warm and 10.08 tok/s cold.
- Admission at 40,046 prompt tokens achieved 1942.62 input tok/s end-to-end; quality near 1,048,576 tokens remains unmeasured.
