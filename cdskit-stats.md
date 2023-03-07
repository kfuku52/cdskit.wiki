`cdskit stats` prints sequence statistics.

### Examples

#### Command
```
cdskit stats --seqfile input.fasta
```

#### input.fasta
```
>scaffold_1
GTCTTGTCCgggcagtcccttggcctcagtgattatgtggtagatgaagc
gggttgtacgttccaatagtgggtatcagagtttttgttatccccttctc
ttgaccagaatatttcaggaccttggagtccctttgcatagagccgaatc
tagaatttcaggcagctctaatgttgtgactgcatcttcgctctataatt
tcaatttggtcaaggttaa...
```

#### stdout
```
Number of sequences: 2
Total length: 62,067,787
Total softmasked length: 38,082,422
Total N length: 0
Total gap (-) length: 0
GC content: 57.8%
```