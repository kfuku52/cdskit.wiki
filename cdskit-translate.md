# cdskit translate

`cdskit translate` converts CDS nucleotide sequences to amino-acid sequences.

## Example

```bash
cdskit translate --seq_file cds.fasta --out_file proteins.fasta --codon_table 1
```

## Stop-aware translation

```bash
cdskit translate --seq_file cds.fasta --out_file proteins.fasta --to_stop yes
```

With `--to_stop yes`, translation stops at the first in-frame stop codon.

## Key options

- `--codon_table INT`: NCBI codon table ID.
- `--to_stop yes|no`: Stop translation at the first stop codon instead of emitting `*`.

## Notes

- Input sequences must be DNA and their lengths must be multiples of three.
- Gap-only codons translate to `-`.
- Mixed gap / ambiguous codons translate to `X`.
