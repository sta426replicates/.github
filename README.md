# How many replicates do you actually need for RNA-seq?

A benchmark of differential expression tools (DESeq2, edgeR, limma-voom, Wilcoxon)
at small sample sizes, implemented as [omnibenchmark](https://omnibenchmark.org) modules.
Random subsets of 2–20 replicates per group, drawn from one yeast experiment
(Schurch et al. 2016) and three human cohorts (lung, skin, kidney), are scored against
the full-replicate comparison of the same dataset.

**Plan:** https://github.com/sta426replicates/sta426_Project

## Modules

| Stage     | Repository | Entrypoints | Outputs |
|-----------|------------|-------------|---------|
| Data      | https://github.com/sta426replicates/sta426_data | `schurch2016`, `ipf`, `psoriasis`, `kirc` | `counts.tsv.gz`, `coldata.tsv` |
| Truth     | https://github.com/sta426replicates/sta426_truth | `default` | `truth.tsv` |
| Subsample | https://github.com/sta426replicates/sta426_subsample | `default` | `counts.tsv.gz`, `coldata.tsv`, `subsample.json` |
| DE        | https://github.com/sta426replicates/sta426_de | `deseq2`, `edger`, `limma_voom`, `wilcoxon` | `de_results.tsv`, `de_info.json` |
| Metrics   | https://github.com/sta426replicates/sta426_metrics | `default` | `scores.json`, `calls.txt` |
| Summary   | https://github.com/sta426replicates/sta426_summary | `default` | `metrics_long.tsv`, `figures.pdf` |

## Contributing

### Change or add a method

- Add an entrypoint to the stage's repository and list it in that repo's `omnibenchmark.yaml`.
- Follow the file formats in the stage's README; the DE output schema
  (`gene, logFC, pvalue, padj`) is shared by every method.
- Add the module to `benchmark.yaml` in the plan repository.

### Test changes in the benchmark

1. Create a branch (`feat/<name>`), using the same branch name across all linked PRs.
2. Run `ob validate plan benchmark.yaml` and `ob run benchmark.yaml --unpinned`.
3. Open a PR to the plan repository; once merged, pin the module's `commit:` to its new hash.
