#### Binary SONIA TCRβ (`humanTRB`) and HLA amino acid residue dosage (Ishigaki et al., 2022) encoding for Emerson et al. (2017) ####

Each productive TCRβ sequence (CDR3, V, J) is encoded via `humanTRB` in SONIA (`Sonia(pgen_model=humanTRB)`) into a binary feature vector $`s \in \{0,1\}^F`$ where $`F = 1797`$.

For each classical HLA locus $`L`$, let $`\mathcal{A}_L`$ represent the set of typed 4-digit classical HLA alleles. For each polymorphic amino acid position $`p`$ at locus $`L`$. define $`m_p`$ as the total number of distinct residues and $`\{a_1,\dots,a_{m_p}\}`$ as the distinct residues. We may partition thus partition $`\mathcal{A}_L`$ via $`\mathcal{A}_L = \bigsqcup_{r=1}^{m_p} \mathcal{A}_{p,r}`$, where $`\mathcal{A}_{p,r}`$ contains all typed 4-digit classical alleles carrying residue $`a_r`$ at site $`p`$.

For each typed 4-digit classical HLA allele $`\alpha`$, `HLA_features.txt` provides binary allele presence $`x_{d,\alpha} \in \{0,1\}`$ (or `NA` when untyped) as opposed to allele counts, diploid allele dosage $`c_{d,\alpha} \in \{0, 1, 2\}`$ is inferred per donor $`d`$ for each $`L`$:

```math
c_{d,\alpha} =
\begin{cases}
    2\, x_{d,\alpha} & \text{if } \sum_{\alpha' \in \mathcal{A}_L} x_{d,\alpha'} = 1 \quad (\text{inferred homozygote}), \\
    x_{d,\alpha}     & \text{if } \sum_{\alpha' \in \mathcal{A}_L} x_{d,\alpha'} = 2 \quad (\text{heterozygote}), \\
    \text{NA}        & \text{if untyped at locus } L.
\end{cases}
```

Thus, the amino acid residue dosage $`g_{d, p, r}`$ for donor $`d`$ at site $`p`$ and residue $`r`$ is $`\sum_{\alpha \in \mathcal{A}_{p,r}} c_{d,\alpha} \in \{0, 1, 2\}`$.

#### References ####

1. Ishigaki, K., Lagattuta, K.A., Luo, Y. et al. HLA autoimmune risk alleles restrict the hypervariable region of T cell receptors. Nat Genet 54, 393–402 (2022). https://doi.org/10.1038/s41588-022-01032-z
2. Emerson, R., DeWitt, W., Vignali, M. et al. Immunosequencing identifies signatures of cytomegalovirus exposure history and HLA-mediated effects on the T cell repertoire. Nat Genet 49, 659–665 (2017). https://doi.org/10.1038/ng.3822
