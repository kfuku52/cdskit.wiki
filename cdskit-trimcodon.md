# cdskit trimcodon

`cdskit trimcodon` removes aligned codon columns using occupancy and ambiguity thresholds.

### Example

```bash
cdskit trimcodon --seqfile alignment.fasta --outfile trimmed.fasta --min_occupancy 0.8 --max_ambiguous_fraction 0.1 --drop_stop_codon yes
```

### How sites are evaluated

For each codon column, `cdskit trimcodon` records:

- occupancy: fraction of sequences with a non-missing codon
- ambiguous fraction: fraction of occupied codons that are ambiguous
- stop-codon presence

Sites are retained only if they satisfy all requested thresholds.

### Key options

- `--min_occupancy FLOAT`: Minimum occupancy required to retain a site.
- `--max_ambiguous_fraction FLOAT`: Maximum allowed ambiguous-codon fraction among occupied codons.
- `--drop_stop_codon yes|no`: Remove sites containing unambiguous stop codons.
- `--report PATH`: Optional JSON or TSV site-level report.

### Notes

- Input sequences must be DNA, aligned, and multiples of three in length.
- Sequence order is preserved in the trimmed output.
