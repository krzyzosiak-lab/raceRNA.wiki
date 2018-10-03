The python script was written by Tomasz Witkos and can be found online [here](https://github.com/krzyzosiak-lab/raceRNA/blob/master/repeatfinder.py). The scripts were used to produce supplementary data and figures presented in: A Potential Role of Extended Simple Sequence Repeats in Competing Endogenous RNA Crosstalk. Witkos TM, Krzyzosiak WJ, Fiszer A and Koscianska E.

## How does it work?
Repeat finder, a string-searching program, identifies RNAs containing single sequence repeats (SSRs). The program requires a list of RNAs (name + sequence) and a sequence of examined repeat, as defined by the user. The user also defines minimum repeat size.

## Input file requirements
The user needs to provide an input file containing RNA sequences in FASTA format. There is no limit of how many sequences can be examined. Please see the example input file *rnalist.txt* for guidance.

## Output file
The user is required to provide a desired name for the output file. The output file lists identified RNAs containing at least one repeat tract of desired length in FASTA format.

## Example
Please run the program using provided *rnalist.txt* as input file and choosing trinucleotide GGG repeat and 5 as a minimum repeat size. As an output (*output_repeatfinder.txt*), only RNA-3 is identified as repeat-containing because of having GGGGGGGGGGGGGGGGGGGGGGGG stretch (located close to its 3’ end).