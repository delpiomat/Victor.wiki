Before you can start using Phylo must be installed properly library [Victor](http://protein.bio.unipd.it/victor/index.php/Installation) .

Phylo makes extensive use of libraries tools and Align2 from Victor

***
## UPGMA
UPGMA (Unweighted Pair Group Method with Arithmetic Mean) is a simple agglomerative (bottom-up) hierarchical clustering method.
Was implemented by [A QUANTITATIVE APPROACH TO A PROBLEMIN CLASSIFICATION ](http://www.jstor.org/stable/2406046)

`.\phylogen --function 0 --in input.FASTA`

if --in not specified use /data/cyc1_input.fasta and print to screen phylogenetic tree in NEWICK format
***
## Neighbor joining
In bioinformatics, neighbor joining is a bottom-up (agglomerative) clustering method for the creation of phylogenetic trees, created by Naruya Saitou and Masatoshi Nei in 1987. For more information about NJ theory read _The Neighbor-joining Method: A New Method for Reconstructing Phylogenetic Trees_

`.\phylogen --function 1 --in input.FASTA`

***
## ClustalW
 Multiple Sequence Alignment by CLUSTALW

`.\phylogen --function 2 --in input.FASTA -t tokensize`

This implementation of ClustalW use Global Alignement if need to align 2 sequence. For more than 2 sequence use _Segment-based multiple sequence alignment [Rausch et al, 2008]_, instead of individual characters align token of sequence (sub string of initial sequence). The token size may be setted by parameter `-t`. 

***
## Default setting

* If `--in` not specified use /data/cyc1_input.fasta and print to screen phylogenetic tree in NEWICK format.

* The default token size (if `-t` not specified) was 10% size of first sequence in file FASTA.

* Example below show how to set different substitution matrix and use different fasta file:<br>
`./phylogen --function 2 -m pam30.dat --in ../../../Scrivania/hemo.fasta -t 12` <br>
use `TAB` on keyboard for choose correct path.

* For more detail use help command `.\phylogen -h`.



 