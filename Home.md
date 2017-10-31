Implementation of sequence alignment using the following algorithms are available.
1. Global alignment
2. Local alignment
3. End space free (dove-tail) alignment
according to Needleman-Wunsch and Smith-Waterman methods.

Program will get the following as input:
1. an integer that denotes which alignment method will be used. Use 1, 2, and 3
for global, local, and dove-tail alignment respectively.
2. name of the le that contains query sequences in Fasta format
3. name of the le that contains database sequences in Fasta format
4. name of the le that contains the alphabet
5. name of the le that contains the scoring matrix for the given alphabet
6. a positive integer k that indicates the number of nearest neighbors
1
7. a negative integer m that indicates the gap penalty