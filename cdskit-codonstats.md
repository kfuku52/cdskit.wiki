# cdskit codonstats

`cdskit codonstats` prints codon-aware sequence statistics and aggregate codon-usage tables.

## Examples

### Per-sequence summary

```bash
cdskit codonstats --seq_file cds.fasta --mode summary
```

This prints one row per sequence with nucleotide length, codon counts, stop-codon count, and GC / GC1 / GC2 / GC3 percentages.

### Aggregate codon usage

```bash
cdskit codonstats --seq_file cds.fasta --mode usage --codon_table 1
```

This prints a `codon / aa / count / fraction` table aggregated across the input set.

### Both tables

```bash
cdskit codonstats --seq_file cds.fasta --mode both
```

## Key options

- `--mode summary|usage|both`: Print the per-sequence summary table, the aggregate usage table, or both.
- `--codon_table INT`: NCBI codon table ID used to interpret stop codons and amino-acid assignments.

## Notes

- Input sequences must be DNA and their lengths must be multiples of three.
- Missing codons are counted separately from ambiguous codons.
- GC statistics are reported for all positions combined and for each codon position separately.
