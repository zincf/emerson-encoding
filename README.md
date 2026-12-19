Binary SONIA TCRb (`humanTRB` from the `SoNNia` package) and HLA amino acid residue dosage (Ishigaki et al., 2022) encoding for Emerson et al. (2017)

Note: because `HLA_features.txt` provides binary allele presence $`x_{d,\alpha} \in \{0,1\}`$ (or `NA` when untyped) rather than explicit copy counts, diploid allele dosage $`c_{d,\alpha} \in \{0, 1, 2\}`$ is inferred per typed donor $`d`$ at each classical HLA locus $`L`$:

```math
c_{d,\alpha} =
\begin{cases}
    2\, x_{d,\alpha} & \text{if } \sum_{\alpha' \in \mathcal{A}_L} x_{d,\alpha'} = 1 \quad (\text{inferred homozygote}), \\
    x_{d,\alpha}     & \text{if } \sum_{\alpha' \in \mathcal{A}_L} x_{d,\alpha'} = 2 \quad (\text{heterozygote}), \\
    \text{NA}        & \text{if untyped or zero-call at locus } L.
\end{cases}
```
