# Plot Recipes

Use bundled scripts first. These notes are only for customization after a template has been copied into the workspace.

## General Matplotlib Aesthetics

These guidelines apply to all matplotlib figures, whether from bundled templates or custom code. They ensure figures are publication-ready for math modeling competition papers.

### Color Palettes

Use built-in colormaps as the first choice:
- **Quantitative/sequential**: `viridis`, `plasma`, `RdBu_r`
- **Categorical**: `tab10`, `Set3`
- **Diverging**: `RdBu_r`, `coolwarm`

```python
colors = plt.cm.viridis(np.linspace(0.1, 0.9, n_categories))
```

### Figure Polish

| Element | Guideline |
|---------|-----------|
| Line plots | `linewidth >= 1.5`, always add markers (`marker='o'` or equivalent) |
| Bar charts | soft fill + white edge: `edgecolor='white', linewidth=0.5` |
| Scatter plots | `alpha=0.7`, `edgecolors='black', linewidth=0.5` |
| Grid | `ax.grid(alpha=0.3, linestyle='--')` |
| Spines | Remove top and right: `ax.spines['top'].set_visible(False)`, `ax.spines['right'].set_visible(False)` |
| Title | **Never use `ax.set_title()`**. Titles belong in the paper's `\caption{}` or `caption:` |
| In-figure text | Only allowed: data marks, axis labels with units, tick labels, legend entries — all in the same language as the paper |
| DPI | `figure.dpi = 150`, `savefig.dpi = 150` |
| Output format | PDF vector (primary), PNG fallback |

### Cross-Platform Chinese Fonts

```python
plt.rcParams['font.sans-serif'] = ['STHeiti', 'SimHei', 'Heiti TC',
    'Arial Unicode MS', 'Hiragino Sans GB', 'PingFang SC',
    'Microsoft YaHei', 'Songti SC', 'DejaVu Sans']
plt.rcParams['axes.unicode_minus'] = False
```

### Library Constraint

Use **only matplotlib** for data-driven figures requested by the modeling workflow. Do not import seaborn, plotly, plotnine, altair, bokeh, or holoviews in competition code.

| Forbidden | Use Instead |
|-----------|-------------|
| `sns.set_style()` | `plt.rcParams` + `ax.grid(alpha=0.3)` |
| `sns.color_palette()` | `plt.cm.viridis(np.linspace(0.1, 0.9, n))` |
| `sns.heatmap()` | `ax.imshow()` + `plt.colorbar()` |
| `sns.despine()` | `ax.spines[...].set_visible(False)` |

---

- SHAP composite: stacked horizontal mean-absolute importance bars plus class/model beeswarm strips and a feature-value colorbar.
- Paired raincloud: half-violins, jittered observations, box geometry, mean diamonds, and connected mean trends.
- ROC with CI: fold curves interpolated to a shared FPR grid, mean curve, standard-deviation band, AUC mean ± sd legend, and diagonal baseline.
- Taylor diagram: polar coordinates with angle `arccos(correlation)` and radius as model standard deviation.
- Correlation grid: lower scatter/fitted CI, diagonal histograms, upper coefficient cells with diverging colors and stars.
- Prediction marginal grid: predicted-vs-actual scatter plus top/right histograms and KDE-like curves.
- 3D tuning surface: `mpl_toolkits.mplot3d`, smooth response surface, colorbar, and checked camera angle.
- Split violin + correlation matrix: signed lower-triangle marker matrix plus left/right half-violin distribution comparison.
- Circular heatmap: polar bars, flipped outer labels, central legend, and ring-specific color scales.
- Chord diagram: outer `Wedge` sectors and translucent Bezier `PathPatch` ribbons.
- Urban cooling composite: stacked city bars, raincloud metric panels, city legend, and boxplots with connected means.
