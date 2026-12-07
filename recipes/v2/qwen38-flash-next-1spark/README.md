# Qwen3.8 Flash Next TensorFold 0.6 (`qwen38-flash-next-1spark` v1.0.0)

Single-Spark TensorFold 0.6 native cooperative CUDA EXL3 3.05bpw configuration with 262K context and 4 parallel slots.

- **Status:** `qualified-with-caveats`
- **Hardware Class:** `dgx-spark-gb10-1x`
- **Model:** `turboderp/Qwen3.8-Flash-Next-exl3` @ `69e33439ae950f17bcbe95c98f117d80f759ab6d`
- **Quantization / Context:** `EXL3 3.05bpw h5 ng5 MTP6; native cooperative TensorFold 0.6` · `262144` tokens
- **Engine / Driver:** `tensorfold` (`spark-docker`) · `sha256:94eb3d874f627a640c6ab841b76513b8890b9723d9a36b41a78eabb87ee33fd3`
- **Launch Flags:** `serve --backend cuda --context 262144 --parallel 4 --no-thinking --no-update-check`
- **Safety Envelope:** min free memory `100 GiB`, max swap `0 MiB`, concurrency `8`, graceful drain `30s`

## Measured Evidence (2026-12-05T00:13:00Z)

- `c1_decode_tok_s`: `80.88`
- `c4_decode_tok_s`: `177.77`
- `prefill_tok_s`: `None`
- `ttft_ms`: `None`
- `startup_seconds`: `None`

## Caveats

- Matched 692-token no-thinking HTTPS sequence measured 117.26 to 119.02 tok/s; C1=80.88 / C4=177.77 aggregate tok/s from matched coding baseline.
- Gateway admission allows 8 requests over 4 backend parallel slots.
