# GLM-5.3 4-bit MLX + MTP (M5 Ultra 512G) (`glm53-4bit-m5-ultra-512g` v0.1.0-exp)

Apple Silicon M5 Ultra 512 GB unified-memory experimental MLX recipe using oMLX 0.8.5, M5 NAX sparse-MLA kernels, and GLM-5.3-MTP-MLX draft speculation.

- **Status:** `experimental`
- **Hardware Class:** `apple-m5-ultra-512g`
- **Model:** `mlx-community/GLM-5.3-4bit` @ `main-pending-pin`
- **Quantization / Context:** `MLX affine 4-bit group_size=64 (389.61 GiB, 91 shards)` · `1048576` tokens
- **Engine / Driver:** `omlx` (`macos-launchd`) · `omlx==0.8.5`
- **Launch Flags:** `--headless`
- **Safety Envelope:** min free memory `32 GiB`, max swap `512 MiB`, concurrency `2`, graceful drain `30s`

## Measured Evidence (2026-12-06T22:51:00Z)

- `c1_decode_tok_s`: `None`
- `c4_decode_tok_s`: `None`
- `prefill_tok_s`: `None`
- `ttft_ms`: `None`
- `startup_seconds`: `None`

## Caveats

- Experimental: hardware bandwidth (940.9 GB/s) and wired cap (480 GiB) verified; A/B hill-climb (vllm-mlx 0.6.0 vs oMLX 0.8.5) and 4-arm guardrail-tax bake-off pending download completion.
