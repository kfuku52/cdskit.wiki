`cdskit printseq` prints a subset of sequences with a regex.

### Example command
## Print a subset of sequences with regex
```
cdskit printseq -s input.fasta -n seq_[AG]
```

```
# input.fasta
>seq_A
AAAAAAAAAAAA
>seq_T
TTTTTTTTTTTT
>seq_G
GGGGGGGGGGGG
>seq_C
CCCCCCCCCCCC
```

```
# output
>seq_A
AAAAAAAAAAAA
>seq_G
GGGGGGGGGGGG
```