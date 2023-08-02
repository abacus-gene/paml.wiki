# Overview

## PAML documentation

Besides this manual, please note the following resources:

* [Ziheng Yang Lab's website](http://abacus.gene.ucl.ac.uk/software/#phylogenetic-analysis-by-maximum-likelihood-paml): this website has information about downloading and compiling PAML programs too.
* [PAML FAQ page](https://github.com/abacus-gene/paml/blob/master/doc/pamlFAQs.pdf): document that compiles various FAQs since PAML 4 was released. Last update: 2005/01/05.
* [PAML discussion group](https://groups.google.com/g/pamlsoftware?pli=1): if you have any questions with regards to using PAML programs, please post them on this discussion Google group, do not open new issues on this GitHub repository. The latter should strictly be used for technical problems with PAML programs.

## What PAML programs can do

The PAML package currently includes the following programs: `baseml`, `basemlg`, `codeml`, `evolver`, `pamp`, `yn00`, `mcmctree`, and `chi2`. A brief overview of the most commonly used models and methods implemented in PAML is provided by [Yang (2007)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2007YangMBEpaml4.v24p1586.pdf). The book [Yang (2006)](http://abacus.gene.ucl.ac.uk/CME/) describes the statistical and computational details. Examples of analyses that can be performed using the package include the following:

* Comparison and tests of phylogenetic trees (`baseml` and `codeml`).
* Estimation of parameters in sophisticated substitution models, including models of variable rates among sites and models for combined analysis of multiple genes or site partitions (`baseml` and `codeml`).
* Likelihood ratio tests (LRTs) of hypotheses through comparison of implemented models (`baseml`, `codeml`, `chi2`).
* Estimation of divergence times under global and local clock models (`baseml` and `codeml`).
* Likelihood (Empirical Bayes) reconstruction of ancestral sequences using nucleotide, amino acid, and codon models (`baseml` and `codeml`).
* Generation of datasets of nucleotide, codon, and amino acid sequence by Monte Carlo simulation (`evolver`).
* Estimation of synonymous and nonsynonymous substitution rates and detection of positive selection in protein-coding DNA sequences (`yn00` and `codeml`).
* Bayesian estimation of species divergence times incorporating uncertainties in fossil calibrations (`mcmctree`).

The strength of PAML is its collection of sophisticated substitution models. Tree search algorithms implemented in `baseml` and `codeml` are rather primitive, so except for very small datasets with say, <10 species, you are better off using another software such as [`raxml-ng`](https://github.com/amkozlov/raxml-ng), [`IQ-TREE`](http://www.iqtree.org/), [`phylobayes`](http://www.atgc-montpellier.fr/phylobayes/), or [`MrBayes`](https://nbisweden.github.io/MrBayes/) to infer the tree topology/ies, which you can then evaluate using `baseml` or `codeml` as input tree/s.

* **`baseml`** and **`codeml`**: The program `baseml` is for maximum likelihood analysis of nucleotide sequences. The program `codeml` is formed by merging two old programs: `codonml`, which implements the codon substitution model of [Goldman and Yang (1994)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1994GoldmanYangMBEv11p725.pdf) for protein-coding DNA sequences, and `aaml`, which implements models for amino acid sequences. These two are now distinguished by the variable `seqtype` in the control file `codeml.ctl`, with `1` for codon sequences and `2` for amino acid sequences. In this document, I use `codonml` and `aaml` to refer to `codeml` with `seqtype = 1` and `seqtype = 2`, respectively. The programs `baseml`, `codonml`, and `aaml` use similar algorithms to fit models by maximum likelihood, the main difference being that **the unit of evolution** in the Markov model, referred to as a "site" in the sequence, is a **nucleotide**, a **codon**, or an **amino acid** for the three programs, respectively.  Markov process models are used to describe substitutions between nucleotides, codons, or amino acids, with substitution rates assumed to be either constant or variable among sites.  
* **`evolver`**: This program can be used to simulate sequences under nucleotide, codon, and amino acid substitution models. It also has some other options such as generating random trees and calculating the partition distances ([Robinson and Foulds 1981](https://www.sciencedirect.com/science/article/abs/pii/0025556481900432)) between trees.
* **`basemlg`**: This program implements the (**continuous**) gamma model of [Yang (1993)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1993YangMBEv10p1396.pdf). It is very slow and unfeasible for data of more than 6 or 7 species. Instead, the discrete-gamma model in `baseml` described in [Yang (1994)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1994YangJMEv39p306.pdf) should be used.
* **`mcmctree`**: This program implements the Bayesian MCMC algorithm of [Yang and Rannala (2006)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2006YangRannalaMBEv23p212.pdf) and [Rannala and Yang (2007)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2007RannalaYangSBv56p453.pdf) for estimating species divergence times.  
* **`pamp`**: This program implements the parsimony-based analysis of [Yang and Kumar (1996)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1996YangKumarMBEv13p650.pdf).
* **`yn00`**: This program implements the method of [Yang and Nielsen (2000)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2000YangNielsenMBEv17p32.pdf) for estimating synonymous and nonsynonymous substitution rates (dS and dN) in pairwise comparisons of protein-coding DNA sequences.  
* **`chi2`**: This calculates the $\chi_{2}$ critical value and p-value for conducting the likelihood ratio test. Run the program by typing its name: `chi2`. Once you do this, the software will print out the critical values for different d.f. (for example, the 5% critical value with d.f. = 1 is 3.84). If you run the program with one command-line argument, the program enters a loop to ask you to input the d.f. and the test statistic and then calculates the p-value. A third way of running the program from the command line is to include the d.f. and test statistic both as command-line argument. For instance:

```sh
chi2
chi2 p
chi2 1 3.84
```

## What PAML programs cannot do

There are many things that you might well expect a phylogenetics package should do, but PAML cannot. Below, you can find a partial list of such limitations, provided in the hope that it might help you avoid wasting time.

* **Sequence alignment**: You should use some other programs such as [`Muscle5`](https://www.drive5.com/muscle/), [`mafft`](https://mafft.cbrc.jp/alignment/software/), or [`BAliPhy`](https://www.bali-phy.org/) (there are many more you can use!) to align the sequences automatically. Manual adjustment does not seem to have reached the mature stage to be entirely trustable so you should always do that with care. If you are constructing thousands of alignments in genome-wide analysis, you should implement some quality control, and, say, calculate some measure of sequence divergence as an indication of the unreliability of the alignment. For coding sequences, you might align the protein sequences and construct the DNA alignment based on the protein alignment.  Note that, if `cleandata = 0`, both ambiguity characters and alignment gaps are treated as ambiguity characters in `baseml` and `codeml`. If `cleandata = 1`, all sites with ambiguity characters and alignment gaps are removed from all sequences before analysis.
* **Gene prediction**: The codon-based analysis implemented in `codonml` (`codeml` for codons with `seqtype = 1`) assumes that the sequences are pre-aligned exons, the sequence length is an exact multiple of 3, and the first nucleotide in the sequence is codon position 1. **Introns, spacers, and other non-coding regions must be removed and the coding sequences must be aligned before running the program**. The program cannot process sequences downloaded directly from GenBank, even though the CDS information is there, nor predict coding regions.
* **Tree search in large data sets**: As mentioned earlier, you should use another program to get a tree or some candidate trees and use them as user trees to fit models that might not be available in other packages.
