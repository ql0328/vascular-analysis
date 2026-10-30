# Fig. S1: eight vascular segment distributions

This folder contains the main eight-panel comparison only. All graph components are retained. The Marmoset #2 largest-component sensitivity test is not included.

![Eight-panel comparison](FigS1_size_normalized_8panels.png)

## Essential files

- `Reviewed_Stats_optimized.ipynb`: portable copy of the plotting notebook, with duplicate saved outputs removed.
- `measurements.npz`: compressed per-segment length and diameter arrays in stored graph units, plus segment and component counts for the four specimens. No graph loading is needed for plotting.
- `manifest.json`: graph filenames/checksums, scale assumptions, measurement-bundle checksum, histogram settings, and package versions.
- `segment_summary.csv`: segment counts, component counts, and summary measurements.
- PNG and PDF: preview and vector figure.
- `requirements.txt`: dependencies for this analysis; use a separate environment from CNN training.

## Reproduce

From this folder, install `python -m pip install -r requirements.txt`, then open `Reviewed_Stats_optimized.ipynb` in Jupyter or another notebook editor using that environment and run all cells. The default reads `measurements.npz` and writes figures and tables to `outputs/`.

To recompute measurements from source graphs, set `USE_BUNDLED_MEASUREMENTS = False` and set `STATS_ANALYSIS_DIR` to their root directory. Preserve the relative paths in `manifest.json`. Graph SHA-256 identities are checked before loading; use only trusted pickle files. Full graph deposits/access identifiers are pending. The bundled measurements reproduce the plots, but do not independently reproduce graph extraction or verify connectivity without those sources.

## Source selection and interpretation

The marmosets use the coordinate-scaled copies (Marmoset #1 ×0.5; Marmoset #2 ×2). The macaques use the original `MKB1connected.gpickle` and `MKB2connected.gpickle`, not the replacement Macaque #1 file in `review_graphs`. All fragments are retained, including the 38,669 components of Marmoset #2.

Marmoset coordinate factors are already applied in the supplied length measurements and are not applied again. Diameter measurements were not rescaled. Nominal display factors are 4.8 µm/unit for marmosets and 24 µm/unit for macaques. These physical conversions remain provisional: matching approximate brain dimensions is not independent spatial calibration. This copy reproduces the current requested figure and is not evidence that its calibration is publication-final.

Density is histogram count divided by all valid measurements and bin width; off-axis tails remain in the denominator. Paired panels use the same 70 bins and x/y limits. The x limit covers at least 98% of each specimen's measurements, and tails are reported. Segment totals include all graph edges; zero/nonfinite lengths are excluded from length distributions. Total length is the sum of valid paths under the stated conversion. Diameter is the mean of positive finite saved diameter samples along a segment.
