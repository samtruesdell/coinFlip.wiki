## You've found the coin flip help pages.

### The files in this project include

* coinFlip.Rproj: R projects use relative directories. The files here assume that you are opening R by opening this file and then running the programs. If you want to run the coin flip example without using a project file you will have to set the working directory first. If you are set up for version control using git you will need to open R using a project file.
* runPre.R: Run this file first. It will clean out the results directory from any old coin flips that are saved there.
* runFlip.R: This file is the the coinflip program itself. It uses a binomial distribution to represent flipping a coin.
* runPost.R: Run this file last. It will read in all the coin flip results in the **/results** directory and then create a figure **coinFlipBarPlot.jpg** which will appear in the main directory.
* .gitignore: contains the names of any files you do not wish git to consider for pushing to a repository.
* hpccFiles: files necessary for running the coinFlip example on a high performance computing cluster