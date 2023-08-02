# PAML Wiki

**PAML** (for **Phylogenetic Analysis by Maximum Likelihood**) is a package of programs for phylogenetic analyses of DNA or protein sequences using maximum likelihood. It is maintained by [**Ziheng Yang**](http://abacus.gene.ucl.ac.uk/) and distributed under the GNU GPL v3.

Before running any of the programs included in the PAML software, please go through the different sections of this Wiki, where a detailed explanation of how to install and run the programs is given. One of the main problems users face is related to **data formatting**. In that way, please make sure that you go through the **section [`Data formatting`](Data-formatting)** before running any PAML program and format your input and control files accordingly.

If you have any questions, please [**first read the FAQs document**](https://github.com/abacus-gene/paml/blob/master/doc/pamlFAQs.pdf) as they might be answered in this document. If not, please [**use the search tool in the PAML discussion group**](https://groups.google.com/g/pamlsoftware) to check whether your question/s have already been asked by other PAML users. If you still cannot find an answer to your questions, please post them in the [**PAML discussion group**](https://groups.google.com/g/pamlsoftware).

## Installation

ANSI C source codes and executable files are distributed for UNIX, Linux, and Mac OS X (see the [latest stable release available on this GitHub repository](https://github.com/abacus-gene/paml/releases)). PAML is not good for tree making, although it may be used to estimate parameters and test hypotheses to study the evolutionary process once you have reconstructed trees using other programs such as [`RAxML-NG`](https://github.com/amkozlov/raxml-ng), [`IQ-TREE`](http://www.iqtree.org/), [`PAUP*`](https://paup.phylosolutions.com/), [`PHYLIP`](https://evolution.genetics.washington.edu/phylip/doc/main.html), [`PhyML`](http://www.atgc-montpellier.fr/phyml/), etc.

To download and install PAML software, please follow the next links in the wiki:

* [Downloading and installing PAML](Installation)
  * [PAML for UNIX/Linux](Installation#paml-for-unixlinux)
  * [PAML for Windows 10 or later](Installation#paml-for-windows-10-or-later)
  * [Old compiled versions of PAML](Installation#old-compiled-versions-of-paml)
    * [PAML for MAC OS X](Installation#paml-for-mac-os-x)
    * [PAML for WINDOWS 9x/NT/2000/XP/Vista 7](Installation#paml-for-windows-9xnt2000xpvista-7)
  * [Graphical user interface: PAML-X](Installation#graphical-user-interface-paml-x)
  * [Running PAML programs](Installation#running-paml-programs)
  * [Example datasets](Installation#example-data-sets)

## Documentation

* [Overview](Overview)
  * [PAML documentation](Overview#paml-documentation)
  * [What PAML programs can do](Overview#what-paml-programs-can-do)
  * [What PAML programs cannot do](Overview#what-paml-programs-cannot-do)
* [Data file formats](Data-formatting)
  * [Sequence data file format](Data-formatting#sequence-data-file-format)
    * [Sequential and interleaved formats](Data-formatting#sequential-and-interleaved-formats)
      * [Species/sequence names](Data-formatting#speciessequence-names)
      * [Option `G`](Data-formatting#option-g)
      * [Option `G` for codon sequences (`codeml` with `seqtype = 1`)](Data-formatting#option-g-for-codon-sequences-codeml-with-seqtype--1)
    * [Site pattern counts](Data-formatting#site-pattern-counts)
  * [Tree file format and representations of tree topology](Data-formatting#tree-file-format-and-representations-of-tree-topology)
    * [Parenthesis notation](Data-formatting#parenthesis-notation)
    * [Tree files produced by `PAUP` and `MacClade`](Data-formatting#tree-files-produced-by-paup-and-macclade)
    * [Branch or node labels](Data-formatting#branch-or-node-labels)
    * [Divergence date symbol `@`](Data-formatting#divergence-date-symbol)
    * [Branch representation of tree topology](Data-formatting#branch-representation-of-tree-topology)
