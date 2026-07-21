# cdskit gapjust

`cdskit gapjust` normalizes runs of `N` to a fixed length. When a matching GFF
file is supplied, feature coordinates after each edited gap are shifted to stay
consistent with the output sequence.

## Example

```bash
cdskit gapjust \
  --seq_file input.fasta \
  --out_file output.fasta \
  --gap_len 100 \
  --gap_just_min 20 \
  --gap_just_max 1000
```

This changes `N` runs of 20–1000 bases to exactly 100 bases. Shorter or longer
runs are left unchanged. Without `--gap_just_min` or `--gap_just_max`, every
`N` run whose length differs from `--gap_len` is adjusted.

## GFF-aware use

```bash
cdskit gapjust \
  --seq_file assembly.fasta \
  --in_gff annotations.gff \
  --out_file assembly.gapjust.fasta \
  --out_gff annotations.gapjust.gff \
  --gap_len 100
```

FASTA record IDs and GFF `seqid` values must match. Coordinates strictly after
an edited gap are shifted by the inserted or removed length; feature phase is
not recalculated.

## Key options

- `--gap_len INT`: Target length for adjusted `N` runs; default `100`.
- `--gap_just_min INT`: Do not extend gaps shorter than this value.
- `--gap_just_max INT`: Do not shorten gaps longer than this value.
- `--threads INT`: Worker threads; `0` uses all detected CPUs.

The input must be DNA. A summary of the number and original sizes of edited
gaps is written to standard error.
