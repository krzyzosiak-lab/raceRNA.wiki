The python script was written by Tomasz Witkos and can be found online [here](https://github.com/krzyzosiak-lab/raceRNA/blob/master/RNAwithmultipleMREfinder.py). The scripts were used to produce supplementary data and figures presented in: A Potential Role of Extended Simple Sequence Repeats in Competing Endogenous RNA Crosstalk. Witkos TM, Krzyzosiak WJ, Fiszer A and Koscianska E.

## How does it work?
*RNA with multiple MRE finder* uses a list of computationally predicted miRNA response elements (MRE) to identify miRNAs with multiple MREs per RNA. The program requires predicted MRE-RNA pairs by TargetScan. More information can be found [here](http://www.targetscan.org/vert_60/). Briefly, TargetScan script predicts MRE sites based on provided RNA and miRNA sequences.

## Input file requirements
The program requires computational predictions of MREs performed by [TargetScan](http://www.targetscan.org//vert_60//vert_60_data_download/targetscan_60.zip) as input. This file lists identified MREs in RNAs, every MRE in single line stating the name of identified miRNA and nucleotide positions of MRE. Please see the example input file *target.txt* for guidance. The user needs to also provide a file with miRNA names (one miRNA per lane) – please see the example input file *mirnas.txt* for guidance. Additionally, the user needs to define minimum cut-off number of MREs per RNA.

## Output file
The user is required to provide a desired name for the output file. The output file lists RNAs with the number of MREs and miRNA names in tab-delimited format.

## Example
Please run the program using provided *target.txt* as TargetScan input file, *mirnas.txt* as list of examined miRNAs and choosing 10 as a minimum MRE number. As an output (*output_RNAwithmultipleMREfinder.txt*), there have been identified 10 MREs of 3 miRNAs (miR-1, miR-2 and miR-4) for RNA-1.