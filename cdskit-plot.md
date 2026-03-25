# cdskit plot

`cdskit plot` renders codon-aware visual summaries from aligned CDS data. The command supports three plotting modes:

- `summary`: Alignment-level QC summary with occupancy and ambiguity lines, threshold overlays, stop-codon markers, and a keep/remove strip.
- `map`: Sequence-by-site codon-state map that highlights complete, missing, ambiguous, and stop codons.
- `msa`: Nucleotide alignment view with amino-acid site numbers, nucleotide site numbers, consensus amino acid/codon rows, and a per-codon amino-acid frequency logo.

The default output format is PDF. Use `--format pdf|svg|png`, or let `--outfile` decide the format automatically from its filename extension.

### Examples

#### Summary plot

```bash
cdskit plot --seqfile alignment.fasta --mode summary --outfile qc-summary.pdf
```

This mode is useful for choosing occupancy and ambiguity thresholds before trimming or filtering.

#### Codon-state map

```bash
cdskit plot --seqfile alignment.fasta --mode map --outfile codon-map.svg --format svg
```

This mode shows how each sequence behaves at each codon site and includes the keep/remove strip derived from the same filtering thresholds used by `trimcodon`.

#### MSA view

```bash
cdskit plot --seqfile alignment.fasta --mode msa --outfile alignment-view.pdf --wrap 60
```

This mode draws the nucleotide alignment as codon-aware blocks. Each sequence row is split into amino-acid and codon panels, and the consensus plus AA-frequency logo are shown above the alignment. `--wrap` must be a multiple of three.

### Common options

- `--outfile PATH`: Output plot path. Use `-` for standard output.
- `--format auto|pdf|svg|png`: Output format. If `auto` is used, the format is inferred from `--outfile`; otherwise PDF is used by default.
- `--width INT`, `--height INT`: Figure size in pixels.
- `--title STR`: Optional plot title.
- `--codontable INT`: NCBI codon table ID.
- `--threads INT`: Number of worker threads for data preparation.

### Threshold-related options

- `--min_occupancy FLOAT`: Minimum occupancy threshold shown in `summary` and used in keep/remove classification.
- `--max_ambiguous_fraction FLOAT`: Maximum ambiguity threshold shown in `summary` and used in keep/remove classification.
- `--drop_stop_codon yes|no`: Treat stop-codon sites as removed in the keep/remove strip.

### Layout options

- `--row_height INT`: Row height for `map` and `msa`.
- `--label_width INT`: Width reserved for sequence labels in `map` and `msa`.
- `--wrap INT`: Number of nucleotide columns per block in `msa`. Must be divisible by three.
- `--top_n INT`: Number of high-ambiguity sequences shown in the side bar chart for `summary` and `map`.

### Input requirements

- Input sequences must be DNA.
- All sequences must already be aligned.
- Sequence lengths must be multiples of three.

### Notes

- `summary` and `map` are useful for alignment QC and trimming decisions.
- `msa` is designed for compact codon-aware visualization of moderate-length alignments.
- The plotting backend uses `matplotlib`, so PDF, SVG, and PNG output are available from the same command.
