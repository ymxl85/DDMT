# ProbDD-DDMT

DDMT with Perses using ProbDD, for C compiler wrong-result bugs.

## Usage

ProbDD-DDMT shares its implementation with [Perses-DDMT](../Perses-DDMT). Apply that patch to WeightDD, then run with `-r perses_probdd`:

```bash
bash run_perses_ddmt.sh benchmark_sets/ddmt_weightdd.txt \
     benchmark_sets/ddmt_weightdd_overrides.ddmt.txt \
     -r perses_probdd -i 5 -j 4 -o result_ddmt_probdd
```

## Results

Final program size in tokens: `median [5 runs]`. **Bold** marks the smaller median.

| Subject | Perses+ProbDD | ProbDD-DDMT |
|---|---|---|
| clang-21582 | 559 [558, 558, 559, 666, 863] | 559 [558, 559, 559, 559, 730] |
| clang-23309 | **464** [442, 464, 464, 475, 483] | 614 [547, 589, 614, 626, 642] |
| clang-27137 | 268 [230, 230, 268, 325, 326] | **183** [178, 178, 183, 242, 273] |
| gcc-60116 | 508 [400, 428, 508, 508, 508] | **507** [432, 493, 507, 547, 547] |
| astra-clang-8 | **273** [273, 273, 273, 273, 273] | 276 [276, 276, 276, 276, 276] |
| astra-gcc-3 | 225 [225, 225, 225, 225, 225] | 225 [225, 225, 225, 225, 225] |
| astra-gcc-5 | **457** [457, 457, 457, 457, 746] | 644 [625, 625, 644, 740, 977] |
| astra-gcc-6 | **186** [186, 186, 186, 186, 265] | 188 [188, 188, 188, 262, 267] |
| astra-gcc-8 | **259** [259, 259, 259, 259, 259] | 266 [234, 266, 266, 266, 266] |
| astra-gcc-25 | **244** [244, 244, 244, 249, 249] | 246 [246, 246, 246, 246, 321] |
| astra-gcc-26 | **249** [244, 244, 249, 249, 319] | 251 [246, 251, 251, 321, 321] |
| astra-gcc-27 | 314 [244, 244, 314, 319, 319] | **246** [246, 246, 246, 316, 316] |
| astra-gcc-28 | **244** [244, 244, 244, 244, 244] | 246 [246, 246, 246, 316, 321] |
| astra-gcc-32 | **171** [171, 171, 171, 171, 171] | 173 [173, 173, 173, 173, 173] |
| astra-gcc-37 | **193** [193, 193, 193, 193, 193] | 209 [209, 209, 209, 209, 209] |
| astra-gcc-40 | 413 [413, 413, 413, 413, 413] | 413 [413, 413, 413, 413, 413] |

Full results: [benchmarks/Compilers](../benchmarks/Compilers/ddmt_vs_baseline.md).
