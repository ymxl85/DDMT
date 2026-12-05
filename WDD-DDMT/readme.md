# WDD-DDMT

DDMT with Perses using WDD, for C compiler wrong-result bugs.

## Usage

WDD-DDMT shares its implementation with [Perses-DDMT](../Perses-DDMT). Apply that patch to WeightDD, then run with `-r perses_wdd`:

```bash
bash run_perses_ddmt.sh benchmark_sets/ddmt_weightdd.txt \
     benchmark_sets/ddmt_weightdd_overrides.ddmt.txt \
     -r perses_wdd -i 5 -j 4 -o result_ddmt_wdd
```

## Results

Final program size in tokens: `median [5 runs]` (Perses+WDD ran once, since it is deterministic). **Bold** marks the smaller median.

| Subject | Perses+WDD | WDD-DDMT |
|---|---|---|
| clang-21582 | 559 | 559 [559, 559, 559, 559, 559] |
| clang-23309 | **475** | 500 [500, 500, 500, 517, 564] |
| clang-27137 | 268 | **267** [267, 267, 267, 267, 287] |
| gcc-60116 | **488** | 547 [547, 547, 547, 547, 547] |
| astra-clang-8 | **273** | 276 [276, 276, 276, 276, 276] |
| astra-gcc-3 | 225 | 225 [225, 225, 225, 225, 226] |
| astra-gcc-5 | 746 | **630** [625, 625, 630, 638, 643] |
| astra-gcc-6 | **265** | 267 [267, 267, 267, 267, 267] |
| astra-gcc-8 | **259** | 266 [266, 266, 266, 266, 266] |
| astra-gcc-25 | **314** | 316 [316, 316, 316, 316, 316] |
| astra-gcc-26 | **314** | 316 [316, 316, 316, 316, 316] |
| astra-gcc-27 | **314** | 316 [316, 316, 316, 316, 316] |
| astra-gcc-28 | **314** | 316 [316, 316, 316, 316, 316] |
| astra-gcc-32 | **171** | 173 [173, 173, 173, 173, 173] |
| astra-gcc-37 | **193** | 209 [209, 209, 209, 209, 209] |
| astra-gcc-40 | 413 | 413 [413, 413, 413, 413, 413] |

Full results: [benchmarks/Compilers](../benchmarks/Compilers/ddmt_vs_baseline.md).
