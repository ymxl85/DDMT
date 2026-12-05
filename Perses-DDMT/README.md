# Perses-DDMT

DDMT for reducing C programs that trigger compiler wrong-result bugs, built on [WeightDD](https://github.com/weightdd/WeightDD). One patch provides three variants:

| Variant | Reducer option |
|---|---|
| Perses-DDMT | `-r perses_ddmin` |
| [ProbDD-DDMT](../ProbDD-DDMT) | `-r perses_probdd` |
| [WDD-DDMT](../WDD-DDMT) | `-r perses_wdd` |

## How it works

A usual oracle compares the buggy compiler with a correct reference compiler. DDMT needs no reference compiler. For a candidate program P:

1. Run the subject's original undefined-behaviour checks.
2. Build an equivalent variant P′ by deleting code that P never executes (EMI).
3. Accept P if the buggy compiler's binaries for P and P′ print different output.

## Usage

```bash
git clone https://github.com/weightdd/WeightDD.git && cd WeightDD
git apply ../DDMT/Perses-DDMT/perses-ddmt.patch
git add -A && git commit -m "Apply Perses-DDMT"

docker run --rm -v $(pwd):/tmp/WeightDD wddartifact/wdd:latest bash -lc \
  "cd /tmp/WeightDD && bash run_perses_ddmt.sh \
     benchmark_sets/ddmt_weightdd.txt benchmark_sets/ddmt_weightdd_overrides.ddmt.txt \
     -r perses_ddmin -i 5 -j 4 -o result_ddmt"
```

Commit after applying the patch. WeightDD resets uncommitted oracle files before each run, so without the commit the runs would use the original oracles.

## Subjects

16 wrong-result bugs:
- **WeightDD (4):** clang-21582, clang-23309, clang-27137, gcc-60116.
- **Astra (12):** subject programs from the Astra artifact (Docker image `astraartifact/astra-artifact:1.0`). DDMT oracles for them are included in the patch.

## Results

See [benchmarks/Compilers](../benchmarks/Compilers/ddmt_vs_baseline.md). In short, across 48 subject × reducer pairs:
- **Output size:** DDMT is smaller in 7 pairs, the same in 9, and within 3 tokens in 20 more.
- **Time:** DDMT takes a median of 1.57× the baseline's wall time.
- **Bug preservation:** every reduced program still triggers the original bug.
