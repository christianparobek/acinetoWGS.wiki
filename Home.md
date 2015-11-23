Welcome to the acinetoWGS wiki!

This is a logbook/repo of the work I'm doing with Hajime to analyze Acineto WGS outbreak data. Here is a list of the methods we're using, with links to their corresponding wikis:

* [pacbioHGAP](https://github.com/christianparobek/acinetoWGS/wiki/pacbioHGAP) - We're going to use Amazon AWS because HTSF is too slow.
* [kraken](https://github.com/christianparobek/acinetoWGS/wiki/kraken) - We want to use `kraken` to confirm the species of our sequenced isolates.
* [alignment_pipeline](https://github.com/christianparobek/acinetoWGS/wiki/alignment_pipeline) - Notes about our current alignment pipeline.
* [velvet](https://github.com/christianparobek/acinetoWGS/wiki/velvet) - Want to do _de novo_ assembly of the Illumina reads to facilitate MLST and resistance gene calling.
* [adegenet](https://github.com/christianparobek/acinetoWGS/wiki/adegenet) - Want to do PCA analysis of our samples prior to doing `outbreaker` investigation on the clusters.
* [outbreaker](https://github.com/christianparobek/acinetoWGS/wiki/outbreaker) - Going to use the `R` package `outbreaker` to integrate genotype data along with Acinetobacter clinical parameters / observed case data to reconstruct the outbreak (Bayesian).
* [pheatmap](https://github.com/christianparobek/acinetoWGS/wiki/pheatmap) - Want to plot a phylogeny alongside a heatmap of nucleotide differences.
* [circos](https://github.com/christianparobek/acinetoWGS/wiki/circos) - Want to use to draw synteny maps between our PB sequencing and a reference genome.
* [mlst](https://github.com/christianparobek/acinetoWGS/wiki/mlst) - Want to determine MLST sequence types for all of the good Acinetobacter samples.
* [oxa51](https://github.com/christianparobek/acinetoWGS/wiki/oxa51) - Searching to see whether _oxa51_ is present in our sequences and whether it has the ISAba1 promoter.
* [Gubbins](https://github.com/christianparobek/acinetoWGS/wiki/gubbins) - Details about how to run `gubbins` on my Juliano Lab desktop, and the results I got. 