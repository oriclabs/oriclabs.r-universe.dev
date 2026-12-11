# oriclabs R-universe

The registry for https://oriclabs.r-universe.dev: `packages.json` lists the R packages it builds.

- **biolang**: the BioLang bioinformatics engine for R. Its package source is
  generated from https://github.com/oriclabs/biolang at each release and kept in
  https://github.com/oriclabs/biolang-r.

```r
install.packages("biolang", repos = c("https://oriclabs.r-universe.dev", "https://cloud.r-project.org"))
```
