Binary SONIA TCRb (`humanTRB`) and HLA amino acid residue dosage (Ishigaki et al., 2022) encoding for Emerson et al. (2017)

Note: because `HLA_features.txt` provides binary allele presence $`x_{d,\alpha} \in \{0,1\}`$ (or `NA` when untyped) rather than explicit copy counts, diploid allele dosage $`c_{d,\alpha} \in \{0, 1, 2\}`$ is inferred per typed donor $`d`$ for each classical HLA locus $`L`$ where $`\mathcal{A}_L`$ represents the set of typed 4-digit classical HLA alleles:

```math
c_{d,\alpha} =
\begin{cases}
    2\, x_{d,\alpha} & \text{if } \sum_{\alpha' \in \mathcal{A}_L} x_{d,\alpha'} = 1 \quad (\text{inferred homozygote}), \\
    x_{d,\alpha}     & \text{if } \sum_{\alpha' \in \mathcal{A}_L} x_{d,\alpha'} = 2 \quad (\text{heterozygote}), \\
    \text{NA}        & \text{if untyped or zero-call at locus } L.
\end{cases}
```

#### References ####

1. Ishigaki, K., Lagattuta, K.A., Luo, Y. et al. HLA autoimmune risk alleles restrict the hypervariable region of T cell receptors. Nat Genet 54, 393–402 (2022). https://doi.org/10.1038/s41588-022-01032-z
2. Emerson, R., DeWitt, W., Vignali, M. et al. Immunosequencing identifies signatures of cytomegalovirus exposure history and HLA-mediated effects on the T cell repertoire. Nat Genet 49, 659–665 (2017). https://doi.org/10.1038/ng.3822
