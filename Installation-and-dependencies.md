# Installation and dependencies

cdskit requires Python 3.9 or newer. Install the current GitHub version with
`pip`:

```bash
python -m pip install git+https://github.com/kfuku52/cdskit.git
cdskit --version
cdskit --help
```

Using `python -m pip` helps ensure that cdskit is installed into the same Python
environment you intend to run.

## Base dependencies

The standard installation includes:

- [Biopython](https://biopython.org/) for sequence and GenBank I/O;
- [NumPy](https://numpy.org/) for numerical operations;
- [Matplotlib](https://matplotlib.org/) for `cdskit plot`.

These dependencies are installed automatically.

## Optional machine-learning dependencies

Lightweight JSON localization models need only the base installation. Pretrained
TargetP-style `.pt` aliases and PyTorch training paths also require:

```bash
python -m pip install 'cdskit[ml] @ git+https://github.com/kfuku52/cdskit.git'
```

If cdskit is already installed, `python -m pip install torch scikit-learn`
installs the same optional runtime dependencies.

The experimental `esm_head` training path additionally requires
`transformers`:

```bash
python -m pip install transformers
```

GPU support is optional. Published cdskit localization models run on CPU; CUDA
or Apple MPS mainly helps when retraining neural models.

## Troubleshooting

- If `cdskit` is not found, confirm that the environment's scripts directory is
  on `PATH`, or run the executable from the same activated virtual environment.
- Use `cdskit COMMAND --help` to check current option names and defaults.
- Boolean options accept `yes/no`, `true/false`, `on/off`, and `1/0`.
- `--threads 0` means all detected CPUs; positive values request that many
  workers.
