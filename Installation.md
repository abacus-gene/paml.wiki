# Downloading and installing PAML

## PAML for UNIX/Linux

1. Clone the [PAML GitHub repository here](https://github.com/abacus-gene/paml) to download the latest version.
2. Now, follow the commands below:

    ```sh
    # Move to the cloned repository. Make sure you have cloned it in the correct
    # location of your local disk.
    cd paml
    # If there are executable files for Windows, you may remove them.
    rm bin/*.exe
    # Move to the `src` directory to compile the software.
    cd src
    make -f Makefile
    # List all the compiled programs that are part of PAML and
    # remove unnecessary files.
    ls -lF
    rm *.o
    # Create a `bin` directory, which you can then export to your PATH.
    mkdir ../bin
    # Move the compiled programs to `bin`.
    mv baseml basemlg chi2 codeml evolver infinitesites mcmctree pamp yn00 ../bin
    # Test that you can run some PAML programs such as BASEML, CODEML, or evolver.
    bin/baseml
    bin/codeml
    bin/evolver
    ```

- Then, you can either export the path to this `bin` directory or include the executable files in a general `bin` directory for all the software that you have on your local disk, e.g., `~/bin`. Whatever you decide to do, please modify your path to include the folder with the PAML programs in the initialization file for the shell. You can use `more /etc/passwd` to see which shell you run. Below, you can find some notes for the C shell and bash shell. There are other shells, but these two are commonly used.
  - If you see `/bin/csh` for your account in the `/etc/passwd` file, you are running the C shell, and the initialization file is `.cshrc` in your root folder.
    - You can use `more .cshrc` to see its content if it is present. Use a text editor (such as `emacs`, `vi`, `SimpleText`, etc.) to edit (or create, if one does not exist) the file, by running something like this:

      ```sh
      emacs .cshrc
      ```

    - Now, insert the following line:

      ```sh
      # Please change <path_to_bin> with the path on your local disk.
      set path = ($path . <path_to_bin>/bin)
      ```

    - The different fields are separated by spaces. Here, `.` means the current folder, and `~/` means your root folder, and `$path` is whatever folders are already in the path.

  - If you see `/bin/bash` in the file `/etc/passwd` for your account, you are running the bash shell, and the initialization file is `.bashrc` or `bash_profile` (type `ls -a ~` to see whether you have one or another).
    - Now, use a text editor to open `.bashrc` and insert the following line:

      ```bash
      # Please change <path_to_bin> with the path on your local disk.
      PATH=$PATH:./:<path_to_bin>/bin/
      ```

    - The command above changes the environment variable `PATH`. The different fields are separated by colon `:`, without spaces. If the file does not exist, please create one (e.g., run `touch ~/.bashrc`).

  - After you have changed and saved the initialization file, every time you start a new shell, the path is automatically set for you. You can then `cd` to the folder which contains your data files and run PAML programs there. If the path is properly set, you will be able to run any of the PAML programs by just typing the file name (e.g., unless you have modified the executable file names, `mcmctree`, `codeml`, etc.).

## PAML for Windows 10 or later

To download the latest stable version of PAML, please go to the [`releases`](https://github.com/abacus-gene/paml/releases) and download the compressed file that best suits your needs (i.e., pre-compiled binaries or source code for your operating system).

If you want to download the latest code available for PAML, you can clone the [PAML GitHub repository here](https://github.com/abacus-gene/paml). You can download a [zip compressed file](https://github.com/abacus-gene/paml/archive/refs/heads/master.zip) to automatically start the download, and then decompress it on your local disk. Alternatively, you can use the command line:

```sh
# Open a terminal on the location where you want to save
# the PAML software.
git clone https://github.com/abacus-gene/paml.git
```

Now, you can use either the [Windows Linux Subsystem](https://learn.microsoft.com/en-us/windows/wsl/install), the [Git Bash](https://gitforwindows.org/), the [Windows Power Shell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.3), or other alternatives to start a command-line shell that you may have installed on your PC to compile the PAML programs:

```sh
# Open a terminal where you have cloned the PAML repository
cd paml
cd src
make -f Makefile
# List all the compiled programs that are part of PAML and
# remove unnecessary files
ls -lF
rm *.o
# Create a `bin` directory, which you can then export to your PATH.
mkdir ../bin
# Move the compiled programs to `bin`
mv baseml basemlg chi2 codeml evolver infinitesites mcmctree pamp yn00 ../bin
```

If you export the PATH to the directory `bin`, you will be able to run the programs from any location of your local disk without needing to type the absolute path.

## Old compiled versions of PAML

The instructions below explain how to download older versions of PAML compatible with Mac OS X (G5 compiler) and Windows 9x/NT/2000/XP/Vista 7.

We have decided to keep this section in case users need to follow the installation steps for the OSs detailed above. Nevertheless, we discourage the installation of older versions as they are out of date. Users may follow the step-by-step installation/compilation guidelines below, but always using the [latest version of the PAML software available here](https://github.com/abacus-gene/paml).

### PAML for MAC OS X

**IMPORTANT**: Please note that the you should always download the latest PAML version from the [PAML GitHub repository](https://github.com/abacus-gene/paml). The notes below are for an earlier version, PAML v4.8a.

A compiled version for Mac OS X of an older version of PAML can be downloaded from the following link: [PAML v4.8a](http://abacus.gene.ucl.ac.uk/software/paml4.8a.macosx.tgz)

If you have a G5 or if you would like to **compile the programs in the PAML software yourself**, please follow the notes below.

*We assume that the Apple XCODE is now automatically installed on your mac. Otherwise, you will have to download and install the mac XCODE system, which includes the C compiler. Without a C compiler, you will get a "Command not found" error when you type `gcc` or `cc` at the command terminal.*

1. Download the archive provided [in this link](http://abacus.gene.ucl.ac.uk/software/paml4.9j.tgz).
2. Open a command terminal (`Applications > Utilities > Terminal`).
3. Remove the `.exe` files from the `bin/` folder.
4. Compile and run the programs from the terminal as follows:
   - Open up the file **Makefile** in the `src/` folder and add `#` at the beginning of the following line to comment it out:

      ```text
      CFLAGS = -O4 -funroll-loops -fomit-frame-pointer -finline-functions
      ```

   - Delete the `#` at the beginning of the line for either G5 or intel, depending on your machine, to uncomment the line.
   - For Mac OS X G5 uncomment the following line:

      ```text
      CFLAGS = -mcpu=G5 -O4 -funroll-loops -fomit-frame-pointer -finline-functions
      ```

   - For Mac OS X intel uncomment the following line:

      ```text
      CFLAGS = -march=pentium-m -O4 -funroll-loops -fomit-frame-pointer -finline-functions
      ```

5. **VERY IMPORTANT**: Please save the file and compile after the programs are successfully compiled, delete the `.o` files and move the executables to the `bin/` folder as follows:

    ```sh
    rm *.o
    mv baseml basemlg codeml pamp evolver yn00 chi2 ../bin
    ```

You may want to `mv` the executables into the `bin/` folder on your accounts rather than the PAML main folder. And finally, if your current folder is not on your search path, you will have to add `./` in front of the executable file name; that is, use `./codeml` to run `CODEML`. See the notes for UNIX systems above.

### PAML for WINDOWS 9x/NT/2000/XP/Vista 7

**IMPORTANT**: Please note that the you should always download the latest PAML version from the [PAML GitHub repository](https://github.com/abacus-gene/paml). The notes below are for an earlier version, PAML v4.9j. If you would like to use the latest stable version on Windows, you can either [download the pre-compiled binaries or the source code from the latest PAML release](https://github.com/abacus-gene/paml). If you want to install PAML from source code, please follow the details given above.

To download the executable files for an earlier version of PAML, PAML v4.9j, please [download the compressed file following this link](http://abacus.gene.ucl.ac.uk/software/paml4.9j.tgz). Then, follow the next steps:

1. Download and save the archive `paml4.9j.tgz` on your local disk. Make sure the extension of the file (`tgz`) did not change with the download.
2. Unpack the archive into a folder (e.g., with Winzip or 7-zip). Remember the name of the folder.
3. The Windows executables are in `paml4.9j/bin/` (you may see `\` instead of `/` to separate the directories, i.e., `paml4.9j\bin\`). You may want to create a folder for local programs and move the PAML executables there. Below, you can find some notes for doing that:
   - Set up a folder of local programs and change the search path. You need to do this for your user account only once. Suppose your user folder is `C:\Users\Ziheng` (please, replace this path with your own path, which will contain your username and your folders names). On Vista or Windows 7, this tends to be the default user folder. On Windows XP, you may see something like `C:\Documents` and `Settings\Ziheng` (again, this is an example, you may see your username instead).
   - Use Windows Explorer to create a folder called `bin` inside your user folder. In this example, `C:\Users\Ziheng\bin`. If you are the superuser/administrator of your PC, you may prefer the folder `C:\bin`. Whatever you choose, remember that this will be the folder for holding executable programs.
4. Next, we will add this folder onto the search path, which the OS uses to search for executable programs. The following is for Windows Vista (the menu may be slightly different on Windows 2000/XP, but similar). Open **Control Panel** and choose **Classic View**. Now, double-click on **System** and choose **Advanced System Settings**. Then, click on the tab **Advanced** and then on the button **Environment Variables**. Under  `User variables`, now double-click on the variable **Path to edit**, then on the **variable value** field, and then move the cursor to the beginning. Now, insert the name of our program folder (e.g., in our example, `C:\Users\Ziheng\Bin` or `C:\Bin`, but please modify according to the folder you have created). Note that you will see a semicolon, which is used to separate the folder names. Be careful not to introduce any errors and keep using the semicolon if you need to include more folders. To save the new settings, please click **OK**.
5. Now, you can copy the PAML executables. Copy or move the pre-compiled executables (`baseml.exe`, `codeml.exe`, `evolver.exe`, `chi2.exe`, etc.) from the `paml4.9j\bin\` folder to the local programs folder you will have created (e.g., `C:\Users\Ziheng\Bin\` in this example). After this, you can execute any of these programs from a command prompt wherever you are. If you like, you can include the version number by renaming the executable files (e.g., `baseml.exe` and `codeml.exe` to `baseml4.exe` and `codeml4.exe`, respectively). In that way, you will then run the program from the command line by typing `codeml4` instead of `codeml`, which is useful if you have several versions installed on your PC
6. Last, you can run a PAML program. Avoid double-clicking the program names from Windows Explorer or will not see any error messages on the screen when the program crashes. Instead, please start a **command prompt** box where you want to start the PAML program you want to run. For example, `Start > Programs > Accessories > Command Prompt`, or `Start > Run` and then type `cmd` and `OK`. You can right-click on the title bar and choose `Properties` to change the size, font, or colour of the window. Now, `cd` to the folder which contains your input files to tun the PAML program you want and type the name of its executable file (e.g., `codeml`, `mcmctree`, etc.). Here, we show how you can `cd` to the PAML folder (suppose you have extracted the archive into `C:\Programs\paml4.9j\`) and run the `codeml` program using the default files.

    ```sh
    C:
    cd \Programs\paml4.9j\
    codeml
    ```

Because there is no executable file called `codeml.exe` (or `codeml.bat`, etc.) in your current folder, the OS will look for it in the folders listed in the environment variable path that you will have already defined. Therefore, the OS will find and execute the file `codeml.exe` in the `C:\Users\Ziheng\Bin` folder, which is the path that we exported in the environment variable in the example above (you will have a different path according to your username and the folder you chose). If you want, you could also use the absolute path to run the PAML programs, although you will need to remember this path! You could type something like the following:

```sh
C:\Programs\paml4.9j\bin\codeml 
```

Some `codeml` analyses use amino acid distance (e.g., `grantham.dat` file in the `dat` directory of the PAML software) or substitution rate matrices (e.g., `wag.dat` file in the `dat` directory of the PAML software). You will then need to copy the necessary file to your current folder or specify its correct path in the control file to run the program. If the path is not correct or not found, the program will ask you to input the full path to that file until found.

## Graphical user interface: PAML-X

A graphical user interface called `PAML-X` has been written by Bo Xu of Institute of Zoology, Chinese Academy of Sciences in Beijing. This GUI is written in Qt and should run on Windows, Mac OS X, and Linux, although the versions for Mac OS X and Linux may not be well tested.

Download and install PAML (see above) and also `PAML-X` (links below). If you want to use **pamlX1.3.1**, you will need to use PAML V4.9 or later. When you run `PAML-X` for the first time, you need to specify the PAML folder name.

- [Source code for `PAML-X`](http://abacus.gene.ucl.ac.uk/software/pamlX1.3.1-src.tgz).
- [Windows executable for `PAML-X`](http://abacus.gene.ucl.ac.uk/software/pamlX1.3.1-win32.tgz).
- [Mac OS X / Linux executable for `PAML-X`](http://abacus.gene.ucl.ac.uk/software/pamlX1.3.1-osx-x86_64.dmg).

**NOTE**: While the Windows executable seems to work fine for Windows users, some Linux/UNIX users may experience issues when compiling the GUI due to incompatibilities with the Qt package. If you are one of these users, you may want to try the following:

- Remove other Qt packages if you had installed them as it may cause issues to have different versions. You can do this via Synaptic or by typing:

    ```sh
    sudo apt-get --purge remove qt*
    ```

- Then, install Qt4:

    ```sh
    sudo apt-get install qt4-default
    ```

- After that, you may want to move to the PAML-X folder with the source code and type:

    ```sh
    qmake pamlX.pro
    make
    ```

If there are no issues, the software should start compiling and, at the end, you should see an executable file called `pamlX` appear.

## Running PAML programs

As indicated above, you run a program by typing its name from the command line. You should know which folder your sequence file, tree file, and control file are, relative to your working folder. If inexperienced, you may copy the executables to the folder containing your data files. Depending on the model used, `codeml` may need a data file such as `grantham.dat`, `dayhoff.dat`, `jones.dat`, `wag.dat`, `mtREV24.dat`, `mtmam.dat`, etc.; so you should copy these files as well. Note that you can find them in the [`dat` directory](https://github.com/abacus-gene/paml/tree/master/dat), which you will have access from your file system once you clone the repository or download the latest release.

The programs produce result files, with names such as `rub`, `lnf`, `rst`, or `rates`. You should not use these names for your own files as otherwise they will be overwritten.

## Example data sets

The [`examples/` folder](https://github.com/abacus-gene/paml/tree/master/examples) contains many example data sets. They were used in the original papers to test the new methods, and I included them so that you could duplicate our results in the papers. Sequence alignments, control files, and detailed readme files are included. They are intended to help you get familiar with the input data formats and with interpretation of the results, and also to help you discover bugs in the program. If you are interested in a particular analysis, get a copy of the paper that described the method and analyze the example dataset to duplicate the published results. This is particularly important because the manual, as it is written, describes the meanings of the control variables used by the programs but does not clearly explain how to set up the control file to conduct a particular analysis.  

- [`examples/HIVNSsites/`](https://github.com/abacus-gene/paml/tree/master/examples/HIVNSsites): This folder contains example data files for the HIV-1 env V3 region analyzed in [Yang et al. (2000b)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2000YangNielsenGoldmanPedersenGeneticsv155p431.pdf). The data set is for demonstrating the `NSsites` models described in that paper, that is, models of variable $\omega$ ratios among amino acid sites. Those models are called the “random-sites” models by [Yang & Swanson (2002)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2002YangSwansonMBEv19p49.pdf) since *a priori* we do not know which sites might be highly conserved and which under positive selection. They are also known as “fishing-expedition” models. The included data set is the 10th data set analyzed by [Yang et al. (2000b)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2000YangNielsenGoldmanPedersenGeneticsv155p431.pdf), and the results are in table 12 of that paper. Look at the [README.txt file](https://github.com/abacus-gene/paml/blob/master/examples/HIVNSsites/README.txt) in that folder.
- [`examples/lysin/`](https://github.com/abacus-gene/paml/tree/master/examples/lysin): This folder contains the sperm lysin genes from 25 abalone species analyzed by [Yang, Swanson & Vacquier (2000a)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2000YangSwansonVacquierMBEv17p1446.pdf) and [Yang and Swanson (2002)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2002YangSwansonMBEv19p49.pdf). The data set is for demonstrating both the “random-sites” models (as in [Yang, Swanson & Vacquier (2000a)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2000YangSwansonVacquierMBEv17p1446.pdf)) and the “fixed-sites” models (as in [Yang and Swanson (2002)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2002YangSwansonMBEv19p49.pdf)). In the latter paper, we used structural information to partition amino acid sites in the lysin into the “buried” and “exposed” classes and assigned and estimated different $\omega$ ratios for the two partitions. The hypothesis is that the sites exposed on the surface are likely to be under positive selection. Look at the [README.txt file](https://github.com/abacus-gene/paml/blob/master/examples/lysin/README.txt) in that folder.
- [`examples/lysozyme/`](https://github.com/abacus-gene/paml/tree/master/examples/lysozyme): This folder contains the primate lysozyme c genes of [Messier and Stewart (1997)](https://pubmed.ncbi.nlm.nih.gov/8990116/), re-analyzed by [Yang (1998)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1998YangMBEv15p568.pdf). This is for demonstrating codon models that assign different $\omega$ ratios for different branches in the tree, useful for testing positive selection along lineages. Those models are sometimes called branch models or branch-specific models. Both the “large” and the “small” data sets in [Yang (1998)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1998YangMBEv15p568.pdf) are included. Those models require the user to label branches in the tree, and the readme file and included tree file explain the format in great detail. See also the section “Tree file and representations of tree topology” later about specifying branch/node labels. The lysozyme data set was also used by [Yang and Nielsen (2002)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2002YangNielsenMBEv19p908.pdf) to implement the so-called “branch-site” models, which allow the $\omega$ ratio to vary both among lineages and among sites. Look at the [README.txt file](https://github.com/abacus-gene/paml/blob/master/examples/lysozyme/README.txt) to learn how to run those models.
- [`examples/MouseLemurs/`](https://github.com/abacus-gene/paml/tree/master/examples/MouseLemurs): This folder includes the mtDNA alignment that [Yang and Yoder (2003)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2003YangYoderSystBiolv52p705.pdf) analyzed to estimate divergence dates in mouse lemurs. The data set is for demonstrating maximum likelihood estimation of divergence dates under models of global and local clocks. The most sophisticated model described in that paper uses multiple calibration nodes simultaneously, analyzes multiple genes (or site partitions) while accounting for their differences, and also account for variable rates among branch groups. The [README.txt file](https://github.com/abacus-gene/paml/blob/master/examples/MouseLemurs/README.txt) explains the input data format as well as model specification in detail. The [README2.txt file](https://github.com/abacus-gene/paml/blob/master/examples/MouseLemurs/README2.txt) explains the *ad hoc* rate smoothing procedure of [Yang (2004)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2004YangAZSv50p645.pdf).
- [`examples/mtCDNA/`](https://github.com/abacus-gene/paml/tree/master/examples/mtCDNA): This folder includes the alignment of 12 protein-coding genes on the same strand of the mitochondrial genome from seven ape species analyzed by [Yang, Nielsen, & Hasegawa (1998)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1998YangNielsenHasegawaMBEv15p1600.pdf) under a number of codon and amino acid substitution models. The data set is the “small” data set referred to in that paper, and was used to fit both the “mechanistic” and empirical models of amino acid substitution as well as the “mechanistic” models of codon substitution. The model can be used, for example, to test whether the rates of conserved and radical amino acid substitutions are equal. See the [README.txt file](https://github.com/abacus-gene/paml/blob/master/examples/mtCDNA/README.txt) for details.
- [`examples/TipDate.HIV2/`](https://github.com/abacus-gene/paml/tree/master/examples/TipDate.HIV2): This folder includes the alignment of 33 SIV/HIV-2 sequences, compiled and analyzed by [Lemey et al. (2003)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC164491/) and re-analyzed by [Stadler and Yang (2013)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/2013StadlerYangSBv62p674.pdf). The [README.txt file](https://github.com/abacus-gene/paml/blob/master/examples/TipDate.HIV2/README.txt) explains how to duplicate the ML and Bayesian results published in that paper. Note that the sample date is the last field in the sequence name.

Some other data files are included in the package as well. The details follow:

- [`brown.nuc`](https://github.com/abacus-gene/paml/blob/master/examples/brown.nuc) and [`brown.trees`](https://github.com/abacus-gene/paml/blob/master/examples/brown.trees): the 895-bp mtDNA data of [Brown et al. (1982)](https://pubmed.ncbi.nlm.nih.gov/6284948/), used in [Yang et al. (1994)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1994YangGoldmanFridayMBEv11p316.pdf) and [Yang (1994b)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1994YangJMEv39p306.pdf) to test models of variable rates among sites.
- [`mtprim9.nuc`](https://github.com/abacus-gene/paml/blob/master/examples/mtprim9.nuc) and [`9s.trees`](https://github.com/abacus-gene/paml/blob/master/examples/9s.trees): mitochondrial segment consisting of 888 aligned sites from 9 primate species ([Hayasaka et al. 1988](https://pubmed.ncbi.nlm.nih.gov/3146681/)), used by [Yang (1994b)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1994YangJMEv39p306.pdf) to test the discrete-gamma model and [Yang (1995)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1995YangGeneticsv139p993.pdf) to test the auto-discrete-gamma models.
- [`abglobin.nuc`](https://github.com/abacus-gene/paml/blob/master/examples/abglobin.nuc) and [`abglobin.trees`](https://github.com/abacus-gene/paml/blob/master/examples/abglobin.trees): the concatenated $\alpha$- and $\beta$-globin genes, used by [Goldman and Yang (1994)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1994GoldmanYangMBEv11p725.pdf) in their description of the codon model. [`abglobin.aa`](https://github.com/abacus-gene/paml/blob/master/examples/abglobin.aa) is the alignment of the translated amino acid sequences.
- [`stewart.aa`](https://github.com/abacus-gene/paml/blob/master/examples/stewart.aa) and [`stewart.trees`](https://github.com/abacus-gene/paml/blob/master/examples/stewart.trees): lysozyme protein sequences of six mammals ([Stewart et al. 1987](https://www.nature.com/articles/330401a0)), used by [Yang et al. (1995b)](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1995YangKumarNeiGeneticsv141p1641.pdf) to test methods for reconstructing ancestral amino acid sequences.
