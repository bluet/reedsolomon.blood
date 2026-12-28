# reedsolomon.blood (`bluet.reedsolomon`)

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
blood pkg add github:bluet/reedsolomon.blood@v0.1.1 --name bluet.reedsolomon --caps Scheduler
```

## Benchmarks (Same Machine, Same 256 MiB Payload)

**Environment**: Intel Xeon W-2245 @ 3.90 GHz (8C/16T, AVX-512), Linux x86-64.  
**Blood**: `0.0.26-dev (#78b55f41)`, `BLOOD_CPU=native --release --opt 3 --lto thin`.  
**Go**: `go1.27.5`, `github.com/klauspost/reedsolomon v1.15.0` (hand-written AVX-512 assembly).

| Config (256 MiB, 16 threads) | Go `klauspost/reedsolomon v1.15.0` | **Blood `bluet.reedsolomon` (0 `unsafe`)** | Delta |
|---|---:|---:|---:|
| **2:3** (Vandermonde) | 25.79 GB/s | **25.65 GB/s** | ~0% (99.5%) |
| **4:6** (Vandermonde) | 26.17 GB/s | **24.49 GB/s** | -6% |
| **8:12** (Vandermonde) | 19.33 GB/s | **22.26 GB/s** | **+15.2% faster!** |
| **16:24** (Vandermonde) | 14.21 GB/s | **18.32 GB/s** | **+28.9% faster!** |

## License

MIT License — see [LICENSE](LICENSE).
