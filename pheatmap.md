We want a Maximum Likelihood tree and a heatmap of nucleotide differences plotted together. 

[Max Likelihood Tutorial](http://cran.r-project.org/web/packages/phangorn/vignettes/Trees.pdf)  
[Phylo + Heatmap Tutorial](http://stackoverflow.com/questions/15153202/how-to-create-a-heatmap-with-a-fixed-external-hierarchical-cluster)

Key points:
* Need a rooted, ultrametric tree
* Added information about number of SNV differences between A03 and others
* Tree is currently NJ... need to talk with Hajime about how to make it a ML