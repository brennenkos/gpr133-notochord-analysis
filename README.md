<div align="center">

# Adhesion GPCR Gpr133 regulates volume control and coordination *in vivo*

*Analysis code · cell volume, volume change and neighbor coordination along the zebrafish notochord*

<sub>BAGNAT LAB &nbsp;·&nbsp; DUKE UNIVERSITY</sub>

</div>

<br>

<table>
<tr><td><sub>RUNNING TITLE</sub></td><td>Gpr133 functions in cell volume control and coordination <i>in vivo</i></td></tr>
<tr><td><sub>PREPRINT</sub></td><td>bioRxiv link to be added</td></tr>
<tr><td><sub>AUTHOR</sub></td><td>Brennen Kosmeh</td></tr>
<tr><td><sub>LANGUAGE</sub></td><td>Python 3.11 &nbsp;·&nbsp; Jupyter notebooks</td></tr>
<tr><td><sub>NOTEBOOKS</sub></td><td>Initial Volume &nbsp;·&nbsp; AP Volume Change &nbsp;·&nbsp; Coordination &nbsp;·&nbsp; Forskolin Washouts</td></tr>
<tr><td><sub>FIGURES</sub></td><td>1H–1R &nbsp;·&nbsp; 4C–4J &nbsp;·&nbsp; 5H–5M &nbsp;·&nbsp; 6D–6K &nbsp;·&nbsp; S2A–S2D &nbsp;·&nbsp; S4A–S4J &nbsp;·&nbsp; S5A–S5O</td></tr>
<tr><td><sub>DATA</sub></td><td>Imaris statistics exports &nbsp;·&nbsp; not yet public</td></tr>
</table>

**Contents** &nbsp; [Repository](#repository) · [Dependencies](#dependencies) · [Running the code](#running-the-code) · [Data](#data) · [Figure map](#figure-map) · [Methods](#methods) · [Methods by figure](#methods-by-figure) · [AI disclosure](#ai-disclosure) · [License](#license)

<br>

## Repository

```
gpr133-notochord-analysis/
├── Initial Volume/        Initial Volume.ipynb        Figures 1H–1L, 4, S4A–C, F–H, S5A–C, F–H, K–M
│                          methods_ap_binning_5dpf.png schematic: AP normalization and binning
├── AP Volume Change/      AP Volume Change.ipynb      Figures 1O–1R, 5H–5M, 6D–6K
├── Coordination/          Coordination.ipynb          Figures 1M–1N, S4D–E, I–J, S5D–E, I–J, N–O
│                          figure_neighborhood.png     schematic: neighbor score
├── Forskolin Washouts/    Forskolin Washouts.ipynb    Supplementary Figure 2
├── environment.yml        package versions
├── AI Disclosure.md
└── LICENSE
```

Each notebook is self-contained and can be run on its own, in any order. Inside, the sections run in the same sequence: a description of what it makes · Imports · Config · Data Processing · Statistics (Initial Volume) · Graph Utilities · one section per figure panel.

<br>

## Dependencies

| Package | Version | Used for |
|:---|:---|:---|
| Python | 3.11.5 | |
| numpy · pandas | 1.24.3 · 2.0.3 | data handling |
| openpyxl | 3.1.5 | reading the Excel exports |
| scipy · statsmodels | 1.11.1 · 0.14.0 | statistics |
| plotly · kaleido | 6.3.0 · 0.2.1 | figures (SVG) and movie frames |
| matplotlib | 3.7.2 | spine plates in the heat-color washout movies |
| pillow · imageio · imageio-ffmpeg | 10.0.1 · 2.31.1 · 0.6.0 | movie assembly (MP4) |

All are pinned in `environment.yml`. Outside Python:

- **Fonts:** IBM Plex Sans must be installed (on macOS, in `~/Library/Fonts`); text widths are measured from the font files. Figures 5–6 use Arial.
- **Platform:** macOS or Linux. Several output folder names contain `:`, which Windows does not allow.
- **Reproducibility:** random seeds are fixed, so every plotted value is identical between runs. Plotly writes random element IDs into each SVG, so re-running gives the same graph but not byte-identical files.

<br>

## Running the code

```
conda env create -f environment.yml
conda activate gpr133
```

1. Place the data in `Data/` at the repository root (see [Data](#data)).
2. Open a notebook in VS Code or Jupyter and run all cells. Notebooks run from their own folder and find the repository root themselves.
3. Graphs appear in `outputs/figures/`, and the plotted values in `outputs/analysis_output/`.

The washout movies take about 10 minutes each. Set `RENDER_MOVIES` or `MOVIES` in the Config cell of `Forskolin Washouts.ipynb` to skip them or render a subset; the movie key (`Washout Heatmap.svg`) is written either way.

<br>

## Data

The input data are Imaris statistics exports (Excel, one sheet per fish) and are not yet public. The notebooks read them from `Data/` at the repository root, which is excluded from version control. Their layout and deposition will be documented here when the data are released.

<br>

## Figure map

Each notebook writes its graphs to `outputs/figures/`, using the same folder and file names as the finalized figure folders below, and the exact values plotted to `outputs/analysis_output/` as CSV. The **Method** column refers to the numbered sections under [Methods](#methods).

### Figure 1 &nbsp;<sub>`Figure 1/`</sub>

| Panel | Graph | Method | Files |
|:---|:---|:---:|:---|
| **1H** | Cells per fish · 2 and 5 DPF, WT vs Mutant | 2 | `1H (Cell Count)/`<br>`fig1_box_cells_per_fish.svg` |
| **1I–1J** | 2 DPF initial volume · AP profile and split violin | 1, 3, 4 | `1I-1L (2:5DPF Init. Volume Plots)/I1-1J (2DPF Init. Volume Plots)/`<br>`initial_volume_2dpf_sd_wt_vs_mut_ap_large_text.svg`<br>`2DPF.svg` |
| **1K–1L** | 5 DPF initial volume · AP profile, split violin, violin on its own axis | 1, 3, 4 | `1I-1L (2:5DPF Init. Volume Plots)/1K-1L (5DPF Init. Volume Plots/`<br>`initial_volume_5dpf_sd_wt_vs_mut_ap_large_text.svg`<br>`5DPF.svg`<br>`initial_volume_5dpf_sd_wt_vs_mut_sina_violin_outlined.svg` |
| **1I–1L** | 2 and 5 DPF, WT and Mutant on one axis | 4 | `1I-1L (2:5DPF Init. Volume Plots)/`<br>`initial_volume_combined_wt_vs_mut_sina_violin_outlined.svg` |
| **1M** | 2 DPF neighbor score | 1, 6 | `1M-1N (2:5DPF Coordination Plots/1M (2DPF Coordination Plots)/`<br>`stacked_k2_clean_2dpf.svg`<br>`stacked_k2_clean_fish_2dpf.svg`<br>`stacked_k2_clean_fish_full_2dpf.svg` |
| **1N** | 5 DPF neighbor score | 1, 6 | `1M-1N (2:5DPF Coordination Plots/1N (5DPF Coordination Plots)/`<br>`stacked_k2_clean_5dpf.svg`<br>`stacked_k2_clean_fish_5dpf.svg`<br>`stacked_k2_clean_fish_full_5dpf.svg` |
| **1M–1N** | Both stages in one figure | 1, 6 | `1M-1N (2:5DPF Coordination Plots/2v5 DPF Combined/`<br>`stacked_k2_clean.svg`<br>`stacked_k2_clean_fish.svg`<br>`stacked_k2_clean_fish_full.svg` |
| **1O–1P** | 2 DPF volume change · WT, Mutant, overlay | 1, 5 | `1O-R (2:5DPF 4H AP Plots)/1O-P (2DPF 4H AP Plots)/`<br>`2 DPF WT.svg`<br>`2 DPF Mutant.svg`<br>`2 DPF WT vs Mutant.svg` |
| **1Q–1R** | 5 DPF volume change · WT, Mutant, overlay | 1, 5 | `1O-R (2:5DPF 4H AP Plots)/1Q-R (5DPF 4H AP Plots)/`<br>`5 DPF WT.svg`<br>`5 DPF Mutant.svg`<br>`5 DPF WT vs Mutant.svg` |
| **1O–1R** | Heat color key, shared by both stages | 5 | `1O-R (2:5DPF 4H AP Plots)/`<br>`2 and 5 DPF Heatmap.svg` |

### Figure 4 &nbsp;<sub>`Figure 4/4.C-D, 4.H-J Int. Volume Plots Slc12a2/`</sub>

| Panel | Graph | Method | Files |
|:---|:---|:---:|:---|
| **4C–4D** | Slc12a2 · 3 DPF WT, non-injected vs injected · AP profile and violin | 1, 3, 4 | `4.C-D 3DPF Slc12a2a Init Volume./`<br>`slc12a2_3dpf_wt_nic_vs_injected_ap_large_text.svg`<br>`slc12a2_3dpf_wt_nic_vs_injected_sina_violin_outlined.svg` |
| **4H** | Slc12a2 · 5 DPF, non-injected vs injected, WT and Mutant on one axis | 4 | `4.H 3:5 Init. Volume Comp./`<br>`slc12a2_nic_vs_injected_wt_and_mut_sina_violin_outlined.svg` |
| **4I–4J** | Slc12a2 · 5 DPF, non-injected vs injected, WT and Mutant · AP profiles and violins | 1, 3, 4 | `4.I-J 5DPF Slc12a2 Init. Volume/`<br>`slc12a2_wt_nic_vs_injected_ap_large_text.svg`<br>`slc12a2_wt_nic_vs_injected_sina_violin_outlined.svg`<br>`slc12a2_mut_nic_vs_injected_ap_large_text.svg`<br>`slc12a2_mut_nic_vs_injected_sina_violin_outlined.svg` |

### Figure 5 &nbsp;<sub>`Figure 5/5.H-M/`</sub>

Calcium channels. One folder per drug arm and genotype: `Control +:+` · `Control -:-` · `Forskolin +:+` · `Forskolin -:-` (+/+ = WT, −/− = Mutant).

| Panel | Graph | Method | Files |
|:---|:---|:---:|:---|
| **5H–5M** | Volume change along the AP axis · Trpv4- and Piezo1-injected, and the combined non-injected controls | 1, 5 | `<arm> <genotype>/`<br>`Trpv4.svg`<br>`Piezo1.svg`<br>`Combined NIC.svg` |
| **5H–5M** | Key to the combined non-injected panel | 5 | `Calcium Channels Combined NIC Key.svg` |
| **5H–5M** | Heat color key for the injected panels | 5 | `Calcium Channels Heatmap.svg` |

### Figure 6 &nbsp;<sub>`Figure 6/6.D-K/`</sub>

Chloride channels, laid out as Figure 5.

| Panel | Graph | Method | Files |
|:---|:---|:---:|:---|
| **6D–6K** | Volume change along the AP axis · Ano1-, Cftr- and Lrrc8d-injected, and the combined non-injected controls | 1, 5 | `<arm> <genotype>/`<br>`Ano1.svg`<br>`Cftr.svg`<br>`Lrrc8d.svg`<br>`Combined NIC.svg` |
| **6D–6K** | Key to the combined non-injected panel | 5 | `Chloride Channels Combined NIC Key.svg` |
| **6D–6K** | Heat color key for the injected panels | 5 | `Chloride Channels Heatmap.svg` |

### Supplementary Figure 2 &nbsp;<sub>`Sup 2. Washouts/`</sub>

| Panel | Graph | Method | Files |
|:---|:---|:---:|:---|
| **S2A** | 1 µM forskolin · one waterfall per fish and phase · WT Fish 4, 5; Mutant Fish 2, 3 | 7 | `S2.A-B 1-5 uM Waterfall Plots/S2.A 1um Washout/<WT \| Mutant>/Fish <N>/`<br>`1um <WT \| Mutant> Fish <N> <Before \| During \| After> (Phase Scale).svg` |
| **S2B** | 5 µM forskolin · WT Fish 3, 4; Mutant Fish 2 | 7 | `S2.A-B 1-5 uM Waterfall Plots/S2.B 5um Washout/<WT \| Mutant>/Fish <N>/`<br>`5um <WT \| Mutant> Fish <N> <Before \| During \| After> (Phase Scale).svg` |
| **S2C–S2D** | Washout movies · pooled, and every fish in its own panel | 1, 7 | `S2.C-D Washout Movies/`<br>`wt_vs_mut_1um_over_5um.mp4`<br>`wt_vs_mut_1um_over_5um_every_fish.mp4` |
| **S2C–S2D** | One movie per fish | 1, 7 | `S2.C-D Washout Movies/Single fish/`<br>`1um_WT_Fish_5_2.10.26.mp4`<br>`1um_WT_6.3.26_Fish_1.mp4` · `_Fish_2.mp4` · `_Fish_3.mp4`<br>`1um_Mutant_Fish_2_9.16.25.mp4` · `1um_Mutant_Fish_3_9.16.25.mp4`<br>`5um_WT_Fish_3_12.5.25.mp4` · `5um_WT_Fish_4_12.5.25.mp4`<br>`5um_Mutant_Fish_2_9.24.25.mp4` |
| **S2C–S2D** | Pooled movie in heat colors, with and without spine plates, and its key | 1, 7 | `S2.C-D Washout Movies/Heat colour iteration/`<br>`wt_vs_mut_1um_over_5um_heat.mp4`<br>`wt_vs_mut_1um_over_5um_heat_spine.mp4`<br>`wt_vs_mut_1um_over_5um_heat_spine_50s.mp4`<br>`Washout Heatmap.svg` |

### Supplementary Figure 4 &nbsp;<sub>`Sup 4. Calcium/`</sub>

Trpv4: panels A–E · Piezo1: panels F–J. `<channel>` is `trpv4` or `piezo1`.

| Panel | Graph | Method | Files |
|:---|:---|:---:|:---|
| **S4A, S4F** | Initial volume violins · WT, Mutant, and both on one axis | 4 | `S4.A,F Init. Volume Violin Plots/<Trpv4 \| Piezo1>/`<br>`<channel>_wt_nic_vs_injected_sina_violin_outlined.svg`<br>`<channel>_mut_nic_vs_injected_sina_violin_outlined.svg`<br>`<channel>_nic_vs_injected_wt_and_mut_sina_violin_outlined.svg` |
| **S4B–C, S4G–H** | Initial volume AP profiles · WT and Mutant | 1, 3 | `S4.B-C,G-H Init. Volume AP Bins/<Trpv4 \| Piezo1>/`<br>`<channel>_wt_nic_vs_injected_ap_large_text.svg`<br>`<channel>_mut_nic_vs_injected_ap_large_text.svg` |
| **S4D–E, S4I–J** | Neighbor score · WT and Mutant columns | 1, 6 | `S4.D-E,I-J Coordination Plots/<Trpv4 \| Piezo1>/`<br>`<channel>_stacked_k2_clean.svg`<br>`<channel>_stacked_k2_clean_fish.svg`<br>`<channel>_stacked_k2_clean_fish_full.svg` |

### Supplementary Figure 5 &nbsp;<sub>`Sup 5. Chloride/`</sub>

Ano1: panels A–E · Cftr: panels F–J · Lrrc8d: panels K–O. `<channel>` is `ano1`, `cftr` or `lrrc8d`.

| Panel | Graph | Method | Files |
|:---|:---|:---:|:---|
| **S5A, S5F, S5K** | Initial volume violins · WT, Mutant, and both on one axis | 4 | `S5.A,F,K Init. Volume Violin Plots/<Ano1 \| Cftr \| Lrrc8d>/`<br>`<channel>_wt_nic_vs_injected_sina_violin_outlined.svg`<br>`<channel>_mut_nic_vs_injected_sina_violin_outlined.svg`<br>`<channel>_nic_vs_injected_wt_and_mut_sina_violin_outlined.svg` |
| **S5B–C, S5G–H, S5L–M** | Initial volume AP profiles · WT and Mutant | 1, 3 | `S5.B-C,G-H,L-M Init. Volume AP Bins/<Ano1 \| Cftr \| Lrrc8d>/`<br>`<channel>_wt_nic_vs_injected_ap_large_text.svg`<br>`<channel>_mut_nic_vs_injected_ap_large_text.svg` |
| **S5D–E, S5I–J, S5N–O** | Neighbor score · WT and Mutant columns | 1, 6 | `S5.D-E,I-J,N-O Coordination Plots/<Ano1 \| Cftr \| Lrrc8d>/`<br>`<channel>_stacked_k2_clean.svg`<br>`<channel>_stacked_k2_clean_fish.svg`<br>`<channel>_stacked_k2_clean_fish_full.svg` |

<br>

## Methods

The notebooks start from the Imaris exports. Upstream, tiled confocal acquisitions were stitched and drift-corrected in Fiji; cells were segmented, manually curated and, for time series, tracked in Imaris; and each curated cell's centroid position (µm) and volume (µm³) were exported, one Excel sheet per fish. **Fish are the unit of replication:** every statistical test runs on per-fish values, and cell counts are given alongside the fish *n*.

### 1 &nbsp;·&nbsp; AP normalization and binning

Using the *x* coordinate of each cell's centroid, AP position is normalized within each fish across its curated cells, running from 0 at the most anterior cell to 1 at the most posterior:

```math
x_i = \frac{X_i - \min_f X}{\max_f X - \min_f X}, \qquad x_i \in [0, 1]
```

For binned analyses the axis is divided into $B$ equal-width bins, and cell $i$ is assigned to bin

```math
b_i = \max\left(1, \lceil B\,x_i \rceil\right), \qquad b_i \in \lbrace 1, \ldots, B \rbrace
```

so that bin $b$ covers $`\left(\tfrac{b-1}{B}, \tfrac{b}{B}\right]`$. Because bins are equal in normalized units, their width in µm scales with the length of each fish.

| Resolution | Used for | Cells per fish per bin | Bin width &nbsp;·&nbsp; 2 DPF | Bin width &nbsp;·&nbsp; 5 DPF |
|:---|:---|:---:|:---:|:---:|
| $B = 25$ | volume change · neighbor score | 4.5 | ~90 µm | ~112 µm |
| $B = 50$ | initial-volume AP profiles | 2.2 | ~45 µm | ~56 µm |

Schematic: [`Initial Volume/methods_ap_binning_5dpf.png`](Initial%20Volume/methods_ap_binning_5dpf.png).

### 2 &nbsp;·&nbsp; Cells per fish

The number of curated cells with a Time-1 volume in each fish, drawn as a box plot with every fish shown. All six pairs of the four groups (2 and 5 DPF, WT and Mutant) are compared with Welch's *t*-test on fish values, Holm-corrected; brackets mark significant pairs only.

### 3 &nbsp;·&nbsp; Initial volume · AP profile

Initial cell volume $`V_i(t_0)`$ (µm³) in $B = 50$ bins. Line: bin mean over the pooled cells of a group. Band: ± SD over cells, describing the spread of cells rather than the precision of the mean. No test is drawn.

### 4 &nbsp;·&nbsp; Initial volume · violins

Every cell is a sina dot (horizontal jitter scaled by the local density, fixed random seed); each fish's mean is an outlined circle; the bar is the mean of the fish means.

| Comparison | Test |
|:---|:---|
| Two groups | Welch's *t*-test on fish means |
| Four groups (2 × 2) | Two-way ANOVA (Type III, sum-coded) on fish means, then four planned comparisons, Holm-corrected; each uses the pooled error term when Levene's test accepts equal variances, otherwise Welch |

Stars: \* *p* < 0.05 &nbsp;·&nbsp; \*\* < 0.01 &nbsp;·&nbsp; \*\*\* < 0.001 &nbsp;·&nbsp; \*\*\*\* < 0.0001.

### 5 &nbsp;·&nbsp; Volume change along the AP axis

For cells measured at more than one timepoint, the change in volume at time $t$ is expressed as a percentage of the cell's initial volume,

```math
\Delta V_i(t) = 100 \times \frac{V_i(t) - V_i(t_0)}{V_i(t_0)}
```

where $t_0$ is the first timepoint at which cell $i$ was measured; timepoints are paired by Imaris TrackID. In Figures 1, 5 and 6 there are two timepoints, 4 h apart, so each cell has a single value. Cells are averaged in $B = 25$ bins.

- **Bars:** bin mean over the pooled cells of a group; error bars are ± SEM over cells (SD / √*n*<sub>cells</sub>).
- **Figure 1** also draws every cell (at its bin's midpoint) and the bin means joined by a line. The heat color scale is shared by 2 and 5 DPF, splits blue / orange at 0 %, runs on a signed-square-root axis, and ends at the most negative and most positive cell.
- **Figures 5–6:** one panel per channel-injected group, one folder per drug arm × genotype. The *Combined NIC* panel overlays the non-injected controls of every channel experiment in the group (overlaid, not pooled). The color scale is linear and symmetric about 0.
- No statistics are drawn on these figures.

### 6 &nbsp;·&nbsp; Neighbor score (coordination)

In contrast to binning, a neighborhood is centered on each cell. Within each fish, cells are ranked by AP position, with $r_i$ the rank of cell $i$, and the neighborhood of cell $i$ is the set of cells within $k$ ranks of it on either side:

```math
N_i = \lbrace\, j : 0 < \lvert r_j - r_i \rvert \le k \,\rbrace, \qquad k = 2
```

so $`\lvert N_i \rvert = 4`$ except for the first and last few cells. No distance cut-off is applied, so every cell is compared with the same number of neighbors regardless of local cell density. The neighbor score is the mean absolute difference between a cell's starting volume and those of its neighbors:

```math
d_i = \frac{1}{\lvert N_i \rvert} \sum_{j \in N_i} \bigl\lvert V_i(t_0) - V_j(t_0) \bigr\rvert
```

A $k = 2$ neighborhood spans a median of ~70–90 µm along the AP axis, comparable to one $B = 25$ bin; because it is defined by rank rather than position, it can extend across a bin boundary. Two properties to note: neighbors are adjacent in AP order but not necessarily in physical contact, and because $d_i$ is in µm³, it scales with cell size.

Schematic: [`Coordination/figure_neighborhood.png`](Coordination/figure_neighborhood.png).

Each fish's scores are averaged in $B = 25$ bins, and a group is drawn as the mean ± SEM over fish.

- **Top row:** the reference group (WT, or non-injected controls).
- **Bottom row:** the comparison group (Mutant, or channel-injected), each fish expressed relative to the reference mean in the same bin; the band around 0 is the reference's own ± SEM.
- **Three versions of each panel:** `_clean` (means only) · `_clean_fish` (fish lines; axes cut at 40k / 80k µm³ in Figure 1, ≈ 99.7th percentile for the channels) · `_clean_fish_full` (every fish inside the axes).
- Channel fish with fewer than 5 cells are left out. No statistics are drawn on these figures.

### 7 &nbsp;·&nbsp; Forskolin washout time course

Each washout was imaged as three acquisitions, 6 min between timepoints: **Before** (5 timepoints), **During** forskolin (20) and **After** washout (20). Imaris TrackIDs are not shared between acquisitions, so matching cells were identified manually; the notebook holds these TrackID tables and combines each cell's tracks under one identifier, on one 45-point timeline. $`\Delta V_i(t)`$ is computed at every timepoint of the cell's trajectory, continuously across the three phases, with $t_0$ its first measured timepoint.

- **Waterfall plots (S2A–B):** one per fish and phase; *x* = cell index in AP order, *y* = $`\Delta V_i(t)`$, color = minutes since the phase began.
- **Movies (S2C–D):** every cell at its normalized AP position, with its height set by $`\Delta V_i(t)`$, so a cell's vertical movement reflects only the change in its own volume; the $B = 25$ bin means are joined by a line. 14 interpolated steps between timepoints, 24 fps, 617 frames. Versions: pooled per group, every fish in its own panel, one movie per fish, and the pooled movie in heat colors (with its key and, optionally, an animated density "spine" of growing and shrinking cells).

<br>

## Methods by figure

Which analytical method draws which panel. Methods are described under [Methods](#methods); every panel's file is listed under [Figure map](#figure-map).

| Method | Notebook | Fig. 1 | Fig. 4 | Fig. 5 | Fig. 6 | Sup. 2 | Sup. 4 | Sup. 5 |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **1** &nbsp; AP normalization and binning | *all four* | I–R | C–D, I–J | H–M | D–K | C–D | B–E, G–J | B–E, G–J, L–O |
| **2** &nbsp; Cells per fish | Initial Volume | H | | | | | | |
| **3** &nbsp; Initial volume · AP profile | Initial Volume | I–L | C–D, I–J | | | | B–C, G–H | B–C, G–H, L–M |
| **4** &nbsp; Initial volume · violins | Initial Volume | I–L | C–D, H, I–J | | | | A, F | A, F, K |
| **5** &nbsp; Volume change along the AP axis | AP Volume Change | O–R | | H–M | D–K | | | |
| **6** &nbsp; Neighbor score (coordination) | Coordination | M–N | | | | | D–E, I–J | D–E, I–J, N–O |
| **7** &nbsp; Forskolin washout time course | Forskolin Washouts | | | | | A–D | | |

<br>

## AI disclosure

AI tools were used to help organize and document this repository; see [`AI Disclosure.md`](AI%20Disclosure.md).

## License

MIT; see [`LICENSE`](LICENSE).

<br>

<div align="center">

<sub>PREPARED BY</sub> &nbsp; Brennen Kosmeh

<sub>Bagnat Lab &nbsp;·&nbsp; Duke University</sub>

</div>
