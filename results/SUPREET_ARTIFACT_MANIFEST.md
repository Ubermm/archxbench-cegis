# Supreet's Artifact Manifest for Saaheer

Date: 2026-07-03

## 1. Benchmark Commit

Runs used:
- **ArchXBench (ResBench)**: `a4a9644` from https://github.com/jultrishyyy/ResBench.git
- **RTLLM**: `41b2689`
- Path: `cegis/tdes/fpga/benchmarks/resbench` (submodule at `a4a9644`)

No local benchmark modifications were made for L5/L6 designs (DCT harness changes from Saaheer's branch are separate).

## 2. L5/L6 Artifact Inventory

All artifacts are in `experiments/` with structure:
```
experiments/{design}/{condition}/{seed}/
  result.json          # full metadata
  decomposition.json   # sub-module plan (C4i/C4tl only)
  verilog/*.v          # generated RTL (C4i/C4tl only, C1/C2g in metrics.json)
```

### aes_encryption (L6)

| Condition | Model | Seed | Solved | Golden Score | Wall (s) | LLM Calls | Artifacts |
|-----------|-------|------|--------|-------------|----------|-----------|-----------|
| C1 | gpt-5.5 | 42 | yes | 8/8 | 402.9 | 5 | result.json |
| C1 | gpt-5.5 | 123 | yes | 8/8 | 429.6 | 5 | result.json |
| C1 | gpt-5.5 | 456 | yes | 8/8 | 428.7 | 5 | result.json |
| C1 | gpt-4o | 42 | no | 0/8 | 66.6 | 5 | result.json |
| C1 | gpt-4o | 123 | no | 0/8 | 57.2 | 5 | result.json |
| C1 | gpt-4o | 456 | no | 0/8 | 149.9 | 5 | result.json |
| C1 | o4-mini | 42 | no | n/a | 232.1 | 5 | result.json |
| C1 | o4-mini | 123 | no | n/a | 245.0 | 5 | result.json |
| C1 | o4-mini | 456 | no | 0/8 | 228.2 | 5 | result.json |
| C2g | gpt-5.5 | 42 | yes | 8/8 | 381.6 | 4 | result.json |
| C4i | gpt-5.5 | 42 | yes | 8/8 | 316.8 | 7 | result.json + verilog/ + decomposition.json |
| C4tl | gpt-5.5 | 42 | yes | 1/8 | 575.6 | 7 | result.json + verilog/ + decomposition.json |

**Note:** C4tl TB-passes but golden 1/8 = false positive. C4i golden 8/8 = real solve.

### aes_decryption (L6)

| Condition | Model | Seed | Solved | Golden Score | Wall (s) | LLM Calls | Artifacts |
|-----------|-------|------|--------|-------------|----------|-----------|-----------|
| C1 | gpt-5.5 | 42 | no | n/a | 460.4 | 5 | result.json |
| C1 | gpt-5.5 | 123 | yes | 8/8 | 461.7 | 5 | result.json |
| C1 | gpt-5.5 | 456 | no | n/a | 462.6 | 5 | result.json |
| C1 | gpt-4o | 42 | no | n/a | 172.2 | 5 | result.json |
| C1 | gpt-4o | 123 | no | 0/8 | 41.8 | 5 | result.json |
| C1 | gpt-4o | 456 | no | n/a | 52.9 | 5 | result.json |
| C1 | o4-mini | 42 | no | 0/8 | 189.4 | 5 | result.json |
| C1 | o4-mini | 123 | no | 0/8 | 204.8 | 5 | result.json |
| C1 | o4-mini | 456 | no | n/a | 222.5 | 5 | result.json |
| C2g | gpt-5.5 | 42 | error | n/a | 418.1 | 0 | result.json (charmap error) |
| C4i | gpt-5.5 | 42 | error | n/a | 516.1 | 0 | result.json (decomposition failed 3/3) |
| C4i | gpt-5.5 | 42 | error | n/a | 423.3 | 0 | result.json (decomposition failed, second run) |
| C4tl | gpt-5.5 | 42 | yes | 0/8 | 405.2 | 6 | result.json + verilog/ + decomposition.json |

**Note:** C4tl TB-passes but golden 0/8 = false positive. C4i decomposition fails on AES. C2g had a charmap encoding error.

### fft_streaming_64pt (L6)

| Condition | Model | Seed | Solved | Golden Score | Wall (s) | LLM Calls | Artifacts |
|-----------|-------|------|--------|-------------|----------|-----------|-----------|
| C1 | gpt-5.5 | 42 | no | 0/1 | 600.4 | 5 | result.json |
| C1 | gpt-5.5 | 123 | no | n/a | 638.5 | 5 | result.json |
| C1 | gpt-5.5 | 456 | no | 0/1 | 579.5 | 5 | result.json |
| C1 | gpt-4o | 42 | no | 0/1 | 58.7 | 5 | result.json |
| C1 | gpt-4o | 123 | no | 0/128 | 67.2 | 5 | result.json |
| C1 | gpt-4o | 456 | no | 0/1 | 51.6 | 5 | result.json |
| C1 | o4-mini | 42 | no | n/a | 227.4 | 5 | result.json |
| C1 | o4-mini | 123 | no | n/a | 214.2 | 5 | result.json |
| C1 | o4-mini | 456 | no | n/a | 219.3 | 5 | result.json |
| C2g | gpt-5.5 | 42 | yes | 128/128 | 625.7 | 7 | result.json |
| C4i | gpt-5.5 | 42 | yes | 0/1 | 317.8 | 6 | result.json + verilog/ + decomposition.json |
| C4tl | gpt-5.5 | 42 | yes | 0/1 | 443.6 | 6 | result.json + verilog/ + decomposition.json |

**Note:** C4i/C4tl TB-pass but golden 0/1 = false positives. C2g golden 128/128 = real solve.

### conv1d (L5)

| Condition | Model | Seed | Solved | Golden Score | Wall (s) | LLM Calls | Artifacts |
|-----------|-------|------|--------|-------------|----------|-----------|-----------|
| C1 | gpt-5.5 | 42 | yes | 16/16 | 355.5 | 5 | result.json |
| C1 | gpt-5.5 | 123 | yes | 16/16 | 275.0 | 5 | result.json |
| C1 | gpt-5.5 | 456 | yes | 16/16 | 213.5 | 5 | result.json |
| C1 | gpt-4o | 42 | no | n/a | 29.8 | 5 | result.json |
| C1 | gpt-4o | 123 | no | n/a | 31.8 | 5 | result.json |
| C1 | gpt-4o | 456 | no | n/a | 34.9 | 5 | result.json |
| C1 | o4-mini | 42 | yes | 16/16 | 131.6 | 5 | result.json |
| C1 | o4-mini | 123 | yes | 16/16 | 120.7 | 5 | result.json |
| C1 | o4-mini | 456 | yes | 16/16 | 123.1 | 5 | result.json |
| C2g | gpt-5.5 | 42 | yes | 16/16 | 87.1 | 1 | result.json |
| C4i | gpt-5.5 | 42 | yes | 16/16 | 127.6 | 5 | result.json + verilog/ + decomposition.json |
| C4i (v2) | gpt-5.5 | 42 | yes | 0/1 | 300.2 | 5 | result.json + verilog/ + decomposition.json |
| C4tl | gpt-5.5 | 42 | yes | 16/16 | 139.9 | 4 | result.json + verilog/ + decomposition.json |
| C4tl (v2) | gpt-5.5 | 42 | yes | 0/16 | 422.0 | 5 | result.json + verilog/ + decomposition.json |

**Note:** v2 rows are from earlier runs before golden-in-loop fix. Use the non-v2 rows.

### conv2d (L5)

| Condition | Model | Seed | Solved | Golden Score | Wall (s) | LLM Calls | Artifacts |
|-----------|-------|------|--------|-------------|----------|-----------|-----------|
| C1 | gpt-5.5 | 42 | no | n/a | 728.8 | 5 | result.json |
| C1 | gpt-5.5 | 123 | no | 2001/4096 | 743.0 | 5 | result.json |
| C1 | gpt-5.5 | 456 | no | n/a | 753.3 | 5 | result.json |
| C1 | gpt-4o | 42 | no | n/a | 30.1 | 5 | result.json |
| C1 | gpt-4o | 123 | no | 0/1 | 40.3 | 5 | result.json |
| C1 | gpt-4o | 456 | no | 0/1 | 60.2 | 5 | result.json |
| C1 | o4-mini | 42 | no | n/a | 181.9 | 5 | result.json |
| C1 | o4-mini | 123 | no | n/a | 189.8 | 5 | result.json |
| C1 | o4-mini | 456 | no | 2686/4096 | 157.9 | 5 | result.json |
| C4i | gpt-5.5 | 42 | yes | 0/1 | 739.0 | 6 | result.json + verilog/ + decomposition.json |
| C4i (v2) | gpt-5.5 | 42 | no | 2548/4096 | 2136.9 | 26 | result.json + verilog/ + decomposition.json |
| C4tl | gpt-5.5 | 42 | yes | 0/1 | 547.5 | 6 | result.json + verilog/ + decomposition.json |
| C4tl (v2) | gpt-5.5 | 42 | no | 0/1 | 1667.1 | 29 | result.json + verilog/ + decomposition.json |

**Note:** C4i/C4tl TB-pass but golden 0/1 = false positives (except v2 C4i which properly fails). No method solves conv2d golden-verified.

### unsharp_mask (L5)

| Condition | Model | Seed | Solved | Golden Score | Wall (s) | LLM Calls | Artifacts |
|-----------|-------|------|--------|-------------|----------|-----------|-----------|
| C1 | gpt-5.5 | 42 | no | n/a | 708.0 | 5 | result.json |
| C1 | gpt-5.5 | 123 | no | n/a | 666.9 | 5 | result.json |
| C1 | gpt-5.5 | 456 | no | n/a | 650.8 | 5 | result.json |
| C1 | gpt-4o | 42 | no | n/a | 75.3 | 5 | result.json |
| C1 | gpt-4o | 123 | no | n/a | 71.1 | 5 | result.json |
| C1 | gpt-4o | 456 | no | 0/1 | 67.4 | 5 | result.json |
| C1 | o4-mini | 42 | no | 61882/65536 | 219.1 | 5 | result.json |
| C1 | o4-mini | 123 | no | 63384/65536 | 223.9 | 5 | result.json |
| C1 | o4-mini | 456 | no | 64250/65536 | 215.8 | 5 | result.json |
| C4i | gpt-5.5 | 42 | yes | 62765/65536 | 289.9 | 6 | result.json + verilog/ + decomposition.json |
| C4tl | gpt-5.5 | 42 | yes | 62256/65536 | 278.3 | 5 | result.json + verilog/ + decomposition.json |

**Note:** TB passes but golden ~96% — not a full solve. No method achieves 65536/65536.

### harris_corner_detection (L5)

| Condition | Model | Seed | Solved | Golden Score | Wall (s) | LLM Calls | Artifacts |
|-----------|-------|------|--------|-------------|----------|-----------|-----------|
| C1 | gpt-5.5 | 42 | no | n/a | 598.8 | 5 | result.json |
| C1 | gpt-5.5 | 123 | no | n/a | 601.3 | 5 | result.json |
| C1 | gpt-5.5 | 456 | no | n/a | 628.1 | 5 | result.json |
| C1 | gpt-4o | 42 | no | n/a | 67.1 | 5 | result.json |
| C1 | gpt-4o | 123 | no | 0/1 | 223.8 | 5 | result.json |
| C1 | gpt-4o | 456 | yes | 16384/16384 | 218.4 | 5 | result.json |
| C1 | o4-mini | 42 | no | 0/1 | 202.4 | 5 | result.json |
| C1 | o4-mini | 123 | no | 0/1 | 223.9 | 5 | result.json |
| C1 | o4-mini | 456 | no | 0/1 | 267.5 | 5 | result.json |
| C2g | gpt-5.5 | 42 | yes | 16384/16384 | 848.2 | 6 | result.json |
| C4i | gpt-5.5 | 42 | yes | 16384/16384 | 437.2 | 7 | result.json + verilog/ + decomposition.json |
| C4i (old) | gpt-5.5 | 42 | yes | 0/1 | 456.8 | 6 | result.json + verilog/ + decomposition.json |
| C4tl | gpt-5.5 | 42 | yes | 0/1 | 527.3 | 6 | result.json + verilog/ + decomposition.json |
| C4tl (v2) | gpt-5.5 | 42 | no | n/a | 1279.0 | 29 | result.json + verilog/ + decomposition.json |

**Note:** C4i golden 16384/16384 is the canonical result (from `experiments/harris_corner_detection/C4i/42/`). The old C4i result at `experiments/C4i/gpt-5.5/harris_corner_detection/42/` has golden 0/1 (pre-golden-fix run).

## 3. Verifier Command

Golden verification is done by `_golden_verify_final()` in `run_aaai.py` (line 267). The procedure:

1. Copy benchmark `inputs/` and `outputs/` dirs + `.mem` files to a temp directory
2. Write generated Verilog modules + testbench to temp dir
3. Compile: `iverilog -g2012 -o sim.vvp *.v`
4. Simulate: `vvp sim.vvp` (cwd = temp dir, timeout 120s)
5. Run `_run_golden_comparison()` which calls the benchmark's `compare_outputs.py`

Each benchmark has its own `compare_outputs.py` at:
```
cegis/tdes/fpga/benchmarks/archxbench/level-{N}/{design}/scripts/compare_outputs.py
```

To manually replay a result:
```bash
cd experiments/{design}/{condition}/{seed}/
# Copy benchmark data
cp -r ../../benchmarks/archxbench/level-{N}/{design}/inputs .
cp -r ../../benchmarks/archxbench/level-{N}/{design}/outputs .
cp ../../benchmarks/archxbench/level-{N}/{design}/*.mem . 2>/dev/null
# Copy testbench
cp ../../benchmarks/archxbench/level-{N}/{design}/tb_{design}.v tb.v
# Compile and simulate
iverilog -g2012 -o sim.vvp verilog/*.v tb.v
vvp sim.vvp
# Compare outputs
python ../../benchmarks/archxbench/level-{N}/{design}/scripts/compare_outputs.py
```

## 4. Folder Structure Key

```
experiments/
  C1/          # Zero-shot pass@5 baselines
  c2g/         # Monolithic CEGIS baselines (old folder structure: c2g/{model}/{design}/{seed}/)
  C4i/         # Legacy C4i results (pre-golden-fix, old folder structure)
  C4tl/        # Legacy C4tl results (pre-golden-fix, old folder structure)
  C4i_v2/      # Second-run C4i results (old folder structure)
  C4tl_v2/     # Second-run C4tl results (old folder structure)
  
  # Canonical results (new folder structure: {design}/{condition}/{seed}/)
  harris_corner_detection/C4i/42/    # golden-verified 16384/16384
  harris_corner_detection/C2g/42/    # golden-verified 16384/16384
  fp_multiplier/C4i/42/              # TB-verified 10/10
  fp_adder/C4i/42/                   # TB-verified 36/36
  gauss_siedel/C4i/42/               # TB-verified 50/50
  newton_raphson_sqrt/C4i/42/        # TB-verified 50/50
  aes_decryption/C4i/42/             # decomposition failed
  dct_idct_8pt_pipelined/C4i/42/     # decomposition failed
```

## 5. Known Issues

- **C4i/C4tl old runs (in `experiments/C4i/`, `experiments/C4tl/`)**: Many show `golden=0/1` because they were run before the golden-in-loop fix. TB said PASS but golden comparison showed failure. These are false positives.
- **aes_decryption C2g**: Failed with `charmap` encoding error, not a real test.
- **conv2d**: No method achieves golden-verified solve. Best is ~62% golden match.
- **unsharp_mask**: TB passes but golden ~96% — not a full solve.
- **fft_streaming_64pt C4i/C4tl**: TB passes but golden 0/1 — false positives. Only C2g solves this (128/128).
