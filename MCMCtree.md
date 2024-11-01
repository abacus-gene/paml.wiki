# :wrench: `MCMCtree`

We are still working on a more interactive tutorial to navigate the settings and usage of the dating program `MCMCtree`. In the meantime, you can consult the [PAML documentation in PDF format](https://github.com/abacus-gene/paml/blob/master/doc/pamlDOC.pdf) for details on the settings you can enable in the control file to run the program. In addition, you may want to consult various resources and tutorials that provide users with guidelines and practical examples to run `MCMCtree` -- we highly recommend you check them out!

## Bayesian timetree inference using the approximate likelihood calculation

----

**RESOURCES AND CITATIONS**<br>

* **Approximate likelihood calculation for Bayesian estimation of divergence times**<br>
  [dos Reis M and Yang Z (2011). Approximate likelihood calculation for Bayesian estimation of divergence times. *Mol. Biol. Evol.* 28, 2161-2172](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2011dosReisYangMBEv28p2161.pdf).

* **Bayesian Molecular Clock Dating Using Genome-Scale Datasets**<br>
  [dos Reis M and Yang, Z (2019). Bayesian Molecular Clock Dating Using Genome-Scale Datasets. *In*: Anisimova, M. (eds) Evolutionary Genomics. Methods in Molecular Biology, vol 1910. Humana, New York, NY](https://link.springer.com/protocol/10.1007/978-1-4939-9074-0_10). 

  > [!IMPORTANT]
  > Remember to [access this chapter and the code used throughout the protocol on the `divtime` GitHub repository maintained by Mario dos Reis](https://github.com/mariodosreis/divtime).

* **Dating Microbial Evolution with MCMCtree**<br>
  [dos Reis M (2022) Dating Microbial Evolution with MCMCtree. *In*: Haiwei Luo (ed.) Environmental Microbial Evolution: Methods and Protocols. Methods in Molecular Biology, vol 2569. Humana, New York, NY](https://link.springer.com/protocol/10.1007/978-1-0716-2691-7_1).<br>

  > [!IMPORTANT]
  > Remember You can [access the code used throughout the protocol on the `microdiv` GitHub repository maintained by Mario dos Reis](https://github.com/dosreislab/microdiv).

----

The approximation for the likelihood calculation implemented in `MCMCtree` ([dos Reis and Yang 2011](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2011dosReisYangMBEv28p2161.pdf)) has been found to be 1000x faster when compared to the exact likelihood calculation ([Battistuzzi et al. 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3203548/)), and has been widely used in Bayesian node-dating analyses with phylogenomic data. For instance, it has been used in mammals ([Meredith et al. 2011](https://pubmed.ncbi.nlm.nih.gov/21940861/); [dos Reis et al. 2012](https://pubmed.ncbi.nlm.nih.gov/22628470/); [Álvarez-Carretero et al. 2022](https://www.nature.com/articles/s41586-021-04341-1)), birds ([Jarvis et al. 2014](https://pubmed.ncbi.nlm.nih.gov/25504713/); [Stiller et al. 2024](https://www.nature.com/articles/s41586-024-07323-1)), metazoans ([dos Reis et al. 2015](https://pubmed.ncbi.nlm.nih.gov/26603774/)), and plants ([Barba-Montoya et al. 2018](https://nph.onlinelibrary.wiley.com/doi/10.1111/nph.15011); [Morris et al. 2018](https://pubmed.ncbi.nlm.nih.gov/29463716/)); and also to study the origin of life on Earth ([Betts et al. 2018](https://pubmed.ncbi.nlm.nih.gov/30127539/); [Moody et al. 2024](https://www.nature.com/articles/s41559-024-02461-1)).

The article cited above ([dos Reis and Yang 2011](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2011dosReisYangMBEv28p2161.pdf)) provides users with the theoretical and technical background required to understand the validation and implementation of the approximate likelihood calculation in `MCMCtree`.

For examples on how to use such an approximation with phylogenomic datasets, users may want to read the [Bayesian Molecular Clock Dating Using Genome-Scale Datasets](https://link.springer.com/protocol/10.1007/978-1-4939-9074-0_10), which includes the code snippets and instructions required to run `MCMCtree` with the example data provided in the [`divtime` GitHub repository maintained by Mario dos Reis](https://github.com/mariodosreis/divtime). Users can also follow the protocol [Dating Microbial Evolution with MCMCtree](https://link.springer.com/protocol/10.1007/978-1-0716-2691-7_1) for an example on how to run `MCMCtree` with microbial datasets, which example data can be accessed in [the `microdiv` GitHub repository maintained by Mario dos Reis](https://github.com/dosreislab/microdiv).

## Bayesian model selection analyses

----

**RESOURCES AND CITATIONS**<br>

* **Using phylogenomic data to explore the effects of relaxed clocks and calibration strategies on divergence time estimation: Primates as a test case**<br>
  [dos Reis M, et al. (2018). Using phylogenomic data to explore the effects of relaxed clocks and calibration strategies on divergence time estimation: Primates as a test case. *Syst. Biol.* 67, 594–615](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2018dosReis.Primates.pdf).

  > [!IMPORTANT]
  > Remember to cite the [`mcmc3r` R package](https://github.com/dosreislab/mcmc3r) if you use it ([see tutorial via this link](https://dosreislab.github.io/2017/10/24/marginal-likelihood-mcmc3r.html)).

----

The paper cited above introduced Bayesian model selection in `PAML`. Both the thermodynamic integration (e.g., [Gelman and Meng, 1998](https://projecteuclid.org/journals/statistical-science/volume-13/issue-2/Simulating-normalizing-constants--from-importance-sampling-to-bridge-sampling/10.1214/ss/1028905934.full), [Lartillot and Philippe, 2006](https://doi.org/10.1080/10635150500433722), [Lepage et al. 2007](https://doi.org/10.1093/molbev/msm193)) and the stepping-stone approach ([Xie et al. 2011](https://pubmed.ncbi.nlm.nih.gov/21187451/)) have been implemented in the [`mcmc3r` R package](https://github.com/dosreislab/mcmc3r). [A very detailed tutorial explaining how to use the functions in the `mcmc3r` R package to generate the file structure and input files required by `MCMCtree` to sample from the power posteriors has been written by Mario dos Reis](https://dosreislab.github.io/2017/10/24/marginal-likelihood-mcmc3r.html). The Bayesian model selection analyses with the `mcmc3r` R package and `MCMCtree` has been already used to find the best-fitting relaxed-clock model (e.g., [dos Reis et al. 2018](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2018dosReis.Primates.pdf), [Álvarez-Carretero et al. 2019](https://academic.oup.com/sysbio/article/68/6/967/5366706), [McGowen et al. 2020](https://pubmed.ncbi.nlm.nih.gov/31633766/)) and the best-fitting tree topology ([Perri et al. 2021](https://www.nature.com/articles/s41586-020-03082-x)).

## Bayesian timetree inference with continuous morphological data

----

**RESOURCES AND CITATIONS**<br>

* **Bayesian estimation of species divergence times using correlated quantitative characters**<br>
  [Álvarez-Carretero S, et al. (2019). Bayesian estimation of species divergence times using correlated quantitative characters. *Syst. Biol.* 68, 967–986](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2019Alvarez-CarreteroSB.pdf).

  > [!IMPORTANT]
  > Remember to cite the [`mcmc3r` R package](https://github.com/dosreislab/mcmc3r) if you use it ([see tutorial](https://github.com/dosreislab/mcmc3r/blob/master/vignettes/Reproduce_Carnivora_analysis.Rmd)).

----

The dating program `MCMCtree` can also be used to infer species divergence times using morphological quantitative data such as geometric morphometrics (GMM) data. Sandra Álvarez-Carretero and Mario dos Reis wrote a [very detailed tutorial explaining how to parse the data in R, how to generate the morphological alignment and format it for `MCMCtree`, and how to enable the analysis of GMM data in `MCMCtree`]((https://github.com/dosreislab/mcmc3r/blob/master/vignettes/Reproduce_Carnivora_analysis.Rmd)).

## Bayesian sequential subtree (BSS) approach

----

**RESOURCES AND CITATIONS**<br>

* **A species-level timeline of mammal evolution integrating phylogenomic data**<br>
  [Álvarez-Carretero S, et al. (2022) A species-level timeline of mammal evolution integrating phylogenomic data. *Nature* 602, 263–267](https://rdcu.be/cDHW7).

  > [!IMPORTANT]
  > Remember to follow the guidelines in [the step-by-step tutorial in the `mammals_dating` GitHub repository maintained by Sandra Álvarez-Carretero to reproduce the analyses detailed in the paper](https://github.com/sabifo4/mammals_dating).

----

Sometimes, approximating the likelihood calculation ([dos Reis and Yang 2011](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2011dosReisYangMBEv28p2161.pdf)) may not be enough to infer evolutionary timelines with large phylogenomic datasets within a reasonable amount of time. In such instances, the BSS approach can be of help!

This Bayesian sequential approach was used by [Álvarez-Carretero et al. (2022)](https://www.nature.com/articles/s41586-021-04341-1) was first validated and applied to infer a species-level timeline of mammal evolution with phylogenomic data of 4,705 mammal species. Sandra Álvarez-Carretero wrote a [step-by-step tutorial that guides used from data filtering to timetree inference, available in the `mammals_dating` GitHub repository that Sandra maintains](https://www.nature.com/articles/s41586-021-04341-1). You will be able to find in-house scripts, input/output files, control files, plots, intermediate files... Everything you may need to reproduce the results reported in the study!

## Cross-bracing (or equality constraints)

----

**RESOURCES AND CITATIONS**<br>

* **The nature of the Last Universal Common Ancestor and its impact on the early Earth system**<br>
  [Moody et al. (2024) The nature of the last universal common ancestor and its impact on the early Earth system. *Nat Ecol Evol* 8, 1654-1666](https://www.nature.com/articles/s41559-024-02461-1).<br>

  > [!IMPORTANT]
  > Remember to follow the step-by-step tutorial available [in the `LUCA-divtimes` GitHub repository maintained by Sandra Álvarez-Carretero to reproduce the analyses detailed in the paper](https://github.com/sabifo4/LUCA-divtimes).

  If you use or adapt the `LUCA-divtimes` protocol (including the in-house scripts) for your analyses, please also cite the following:<br>

  **Sandra Álvarez-Carretero. (2024). sabifo4/LUCA-divtimes: v1.0.1 (LUCAdivtimes-v1.0.1). Zenodo. https://doi.org/10.5281/zenodo.12731583**

----

All the timetree inference analyses carried out throughout this study have been thoroughly documented in a reproducible workflow by Sandra Álvarez-Carretero in the [`LUCA-divtimes` GitHub repository](https://github.com/sabifo4/LUCA-divtimes), which she actively maintains. Once users clone this repository, they can navigate the file structure and go through all the README files, where extensive documentation and justifications for each analyses have been given. Users can also find in-house scripts to run PAML programs in a HPC (some settings may need to be adapted depending on the scheduler used) and to carry out MCMC diagnostics in R. Explanations to enable cross-bracing in `MCMCtree`, as well as in-house scripts to calibrate the tree topology in `MCMCtree` format, are also provided in the repository.
