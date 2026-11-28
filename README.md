# tritium

Release binaries of tritium, a personal research project into query engines.

The source code is not published. Use is free, including benchmarking and publishing the results: see [LICENSE](LICENSE).

## The binaries

| file | for |
|---|---|
| `tritium-linux-x86_64` | Linux on x86-64-v3: Intel Haswell, AMD Zen and later (AVX2, BMI2, FMA) |
| `tritium-linux-aarch64` | Linux on AArch64, ARMv8.2-A and later: Arm Neoverse N1, AWS Graviton 2 and later |
| `SHA256SUMS` | their checksums |

They need glibc 2.38 or later (Ubuntu 24.04, Debian 13) and, on x86-64, zlib (`libz.so.1`).

```
curl -LO https://github.com/xmaton/tritium-release/releases/download/v0.2.0/tritium-linux-$(uname -m)
curl -LO https://github.com/xmaton/tritium-release/releases/download/v0.2.0/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
chmod +x tritium-linux-$(uname -m)
./tritium-linux-$(uname -m) --data DIR     # each DIR/*.parquet as a table, an interactive prompt
```
