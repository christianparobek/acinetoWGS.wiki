`outbreaker` [Documentation](http://cran.r-project.org/web/packages/outbreaker/outbreaker.pdf)  
`outbreaker` [Tutorial](https://a4948e14-a-62cb3a1a-s-sites.googlegroups.com/site/therepiproject/outbreaker-intro.pdf?attachauth=ANoY7cq4FB8ojIwxPWn-PY-T2JYjpo8U-HmU7gQoxB-NagMJxmWUk85QhSgnyOEjVqkWwwMntEJQnt3P9wqJvLCwlCrsuuYlIHscbtOQit8WZnI-YFijVPnEDEy7n_02oEZZa3u6-A8a7syUTgNkLJCWTkna2_cEmDReJpBEK3Pu-ZgEIDkN8H8qlcHFSxso0-Hg7E6pLYq29r-78zM-EbHvDAYdzRRYIUp49vjhg20tC4SvW_j5Q3s%3D&attredirects=0)  
`outbreaker` [CRAN](http://cran.r-project.org/web/packages/outbreaker/index.html)

Want to use `outbreaker` for a Bayesian reconstruction of the outbreak history that integrates dates of sample collection as well as the expected infectious period of an _Acinetobacter_ patient.

We need three data types for this analysis:

1. `.fasta` of all the **good** (n ~ 42) _Acinetobacter_ sequences. To get these good ones, we removed the worst-covered 6 samples: A04, A06, A12, A13, A44, A47. These six samples were much lower coverage than the other 42 samples, and all had < 35% of the genome covered to 10x depth.
2. `w` - the distribution of the time it takes one individual to infect others. According to Jombart: Usually the best proxy for it will be the serial interval (time between symptom onsets of successive cases on a transmission chain).
3. A vector of dates, in `outbreaker`'s special date format.

#### Transmission Network
We've aligned our short reads to George's HGAP assembly of isolate A03 (2 cells, 30ish contigs, with largest being 2M+). For a while I had a problem with the likelihood of the `outbreaker()` function being zero, but I went back and discovered that when I split the multiVCF file into individual VCFs so that I could generate individual fastas, all the individual VCFs had all SNPs in them, which was causing the problems. Now the likelihoods are good and the chains are converging (when we run `outbreaker.parallel()`).

We've chosen `w` to be a log-normal distribution, since this distribution is good for variables that are the multiplicative product of many independent positive random variables (eg. immune status, initial infectious dose, abx status and resistance, etc.). Also, the log-norm distribution makes sense clinically. 

#### Mutation Rate Analysis
For mutation rate, we used outbreaker's mu estimates. Initially looked at mu for all 42 good samples analyzed together, but that produced a distinctly trimodal graph, and the mutation rate was about an order of magnitude higher than what has been previously reported. So, I looked at the two main outbreak strains separately (sometimes called "yellow" and "green" because of the pen color I used to circle them on the PCA). When looking at it separately, the mutation rate was in a much more reasonable range, so we're going to go with these estimates.

| Cluster  | Mean Mut Rate /Nuc /Day (/Genome /Yr)  | 95% Conf. Interval                      |
| :-------:|:--------------------------------------:| :--------------------------------------:|
| Green    | 6.240e-09 (10.162)                     | 4.395e-09 - 1.502e-08 (7.158 - 24.459)  |
| Yellow   |  1.664e-08 (27.092)                    | 3.274e-09 - 8.561e-08 (5.332 - 139.410) |