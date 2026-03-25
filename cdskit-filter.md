# cdskit filter

`cdskit filter` removes CDS records that fail sequence-level quality rules.

### Example

```bash
cdskit filter --seqfile input.fasta --outfile filtered.fasta --drop_internal_stop yes --max_ambiguous_codon_rate 0.1 --dedup keep-longest
```

### What can be filtered

- Non-triplet sequence lengths.
- Gap-only sequences.
- Sequences with internal in-frame stop codons.
- Sequences whose ambiguous-codon rate exceeds a threshold.
- Duplicate IDs, resolved by `keep-first` or `keep-longest`.

### Key options

- `--drop_non_triplet yes|no`: Drop sequences whose length is not divisible by three.
- `--drop_gap_only yes|no`: Drop sequences composed entirely of missing characters.
- `--drop_internal_stop yes|no`: Drop sequences with internal stop codons.
- `--max_ambiguous_codon_rate FLOAT`: Maximum allowed ambiguous-codon fraction.
- `--dedup no|keep-first|keep-longest`: Duplicate-ID handling after filtering.
- `--report PATH`: Optional JSON or TSV report listing kept and dropped IDs.

### Notes

- Input sequences must be DNA.
- The command filters whole sequences, not alignment columns.
