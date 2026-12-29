# reedsolomon.blood (`bluet.reedsolomon`)

[![BloodPkg](https://bloodpkg.org/badge/bluet/reedsolomon.blood.svg)](https://bloodpkg.org/pkg/bluet/reedsolomon.blood/)

High-performance, **zero-`unsafe`**, **zero-capability (`caps: []`)**, **zero-FFI** GF(2⁸) Reed-Solomon erasure coding library for [Blood](https://blood-lang.org/) — **outperforming Go's hand-written AVX-512 `klauspost/reedsolomon v1.15.0` by +15% on 8:12 and +29% on 16:24** in 100% safe Blood.

Bit-identical to `klauspost/reedsolomon` & Intel ISA-L (`GF(2^8)` primitive polynomial `0x11d`). Built for [BunkerVault](https://bunkervault.io/) / VORC.

## Features

- **Zero `unsafe`, Zero C, Zero Hand-Written Assembly, Minimal Capabilities (`caps: [.Scheduler]`)**: Pure CPU parallelism via `std.tasks.Tasks` only — zero `.Fs`, `.Net`, `.Env`, `.Process`, or FFI access.
- **512-bit AVX-512 Split-Nibble SIMD (`std.simd.u8x64.swizzle`)**: Precomputed 64-byte split-nibble tables hoisted into ZMM registers, outer-`d` inner-`pos` L1/L2-tiled fused 1p/2p/4p kernels, pure-XOR fast path for `coeff == 1`, and LLVM automatic `vpternlogq $0x96` 3-input fused XOR lowering.
- **Vandermonde & Cauchy Matrices**: Bit-identical parity output verified against `github.com/klauspost/reedsolomon v1.15.0` for both matrix families.
- **Full Arbitrary Reconstruction (`reconstruct_data`)**: Gaussian elimination over GF(2⁸) recovers any `<= P` missing shards.
- **Single-Core (`encode`) & Multi-Core (`encode_striped_parallel` via `std.tasks.Tasks`)**.

## Requirements

- **Blood `>= v0.0.25`** (tested on `v0.0.26-dev #78b55f41`, uses `std.simd.u8x64.swizzle` and `std.tasks.par_for_chunks_mut`).
- Clang 16+ & `lld` for native builds.

## Installation

```sh
blood pkg add github:bluet/reedsolomon.blood@v0.2.0 --name bluet.reedsolomon --caps Scheduler
```

## Benchmarks (Same Machine, Same 256 MiB Payload)

**Environment**: Intel Xeon W-2245 @ 3.90 GHz (8C/16T, AVX-512), Linux x86-64.  
**Blood**: `v0.0.25` (stable) & `v0.0.26-dev (#78b55f41)`, `BLOOD_CPU=native --release --opt 3 --lto thin`.  
**Go**: `go1.27.5`, `github.com/klauspost/reedsolomon v1.15.0` (hand-written AVX-512 assembly).

| Benchmark (256 MiB, 16 threads) | Go `klauspost/reedsolomon v1.15.0` | **Blood `bluet.reedsolomon v0.2.1` (0 `unsafe`)** | Delta |
|---|---:|---:|---|
| **Encode 2:3** (Vandermonde) | 25.79 GB/s | **31.38 – 32.74 GB/s** | **+27.0% faster** |
| **Encode 4:6** (Vandermonde) | 26.17 GB/s | **30.80 – 31.15 GB/s** | **+19.0% faster** |
| **Encode 8:12** (Vandermonde) | 19.33 GB/s | **28.67 – 29.96 GB/s** | **+55.0% faster** |
| **Encode 16:24** (Vandermonde) | 14.21 GB/s | **21.28 – 23.13 GB/s** | **+62.8% faster** |
| **Reconstruct1 2:3** (1 missing shard) | 14.73 GB/s | **23.47 GB/s** | **+59.3% faster** |
| **Reconstruct1 4:6** (1 missing shard) | 20.16 GB/s | **27.40 GB/s** | **+35.9% faster** |
| **Reconstruct1 8:12** (1 missing shard) | 28.22 GB/s | **30.94 GB/s** | **+9.6% faster** |
| **Reconstruct1 16:24** (1 missing shard) | 34.05 GB/s | **31.13 GB/s** | -8.6% (up from 26.55 GB/s via `tile_4in_1out`) |

## License

MIT License — see [LICENSE](LICENSE).
