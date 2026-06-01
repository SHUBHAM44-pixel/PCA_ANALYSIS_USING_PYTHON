# PCA Analysis with Animated 3D Visualization

This repository contains `pca.ipynb` which generates synthetic 3D data, performs PCA-related analysis, and visualizes results.

**Requirements**
- Python 3.8+
- Install required packages:

```
pip install numpy pandas scikit-learn matplotlib plotly imageio
```

**Quickstart**
- Open and run the notebook: [pca.ipynb](pca.ipynb)
- Run all cells from the top so `df1`, `eigen_vectors`, and `fig` are available.

**Generate a rotating GIF (matplotlib)**
Add and run this cell after the notebook cells that define `df1` and `eigen_vectors`:

```python
# Create a rotating GIF of the 3D scatter (requires imageio)
from matplotlib import pyplot as plt
import imageio
import os

frames = []
fig = plt.figure(figsize=(6,6))
ax = fig.add_subplot(111, projection='3d')
ax.scatter(df1['feature_1'], df1['feature_2'], df1['feature_3'],
           c=df1['targets'].astype(int), cmap='viridis', s=40)

# Save frames while rotating the view
for angle in range(0, 360, 10):
    ax.view_init(elev=30, azim=angle)
    tmpfile = f'_pca_frame_{angle}.png'
    plt.savefig(tmpfile, bbox_inches='tight')
    frames.append(imageio.imread(tmpfile))

# Write GIF
imageio.mimsave('animation.gif', frames, fps=10)

# Cleanup temporary files
for f in frames:
    pass
for angle in range(0, 360, 10):
    try:
        os.remove(f'_pca_frame_{angle}.png')
    except OSError:
        pass

plt.close(fig)
```

After running this, `animation.gif` will be created in the repository root. You can embed it in this README by adding:

```
![PCA rotation](animation.gif)
```

**Alternative: interactive Plotly export**
If you used the Plotly `fig` in the notebook you can export an interactive HTML instead:

```python
fig.write_html('pca_plot.html')
```

Open `pca_plot.html` in a browser or commit it to the repo for an interactive view.

**Notes**
- The GIF generation code depends on `df1` being present in the notebook namespace. Run preceding cells first.
- For higher-quality GIFs, increase figure size, save at higher DPI, or use fewer degrees per frame.

---

File: [pca.ipynb](pca.ipynb)
