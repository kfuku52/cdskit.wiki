`cdskit hammer` removes less-occupied codon columns from a gappy alignment. To remove gap-only sites, specify `--nail 1`. To remove all gap-containing sites, specify `--nail all`.

### Example

#### Command
```
cdskit hammer --seqfile input.fasta --outfile output.fasta --nail 4
```

#### input.fasta
```
>seq1
---ATGTAAATTATGTTGAAG---TGATGA---
>seq2
---ATGTNAATTATGTTGAAG---TATTGA---
>seq3
---ATGTGAATTATGTTGAAG---TATTGA---
>seq4
---ATGTAAATT---TTGANG---TATTGATTTTCATCA
>seq5
---ATGTAAATTATGTTGANG---TATTGATTTTCATCA
>seq6
---ATGTAAATT---TTGANG---TATTGATTTTCATCA
```

#### output.fasta
```
>seq1
ATGATTATGTTGTGA
>seq2
ATGATTATGTTGTAT
>seq3
ATGATTATGTTGTAT
>seq4
ATGATT---TTGTAT
>seq5
ATGATTATGTTGTAT
>seq6
ATGATT---TTGTAT
```