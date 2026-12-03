# olympus-data

Data files the Olympus app downloads on first use (each one SHA-256 checked by the app). No code lives here. Every file is
attributed to its source below and keeps its source's licence; files derived from a source are shared under the same terms.
**Non-commercial use only** while the CQ500-derived phantom is here.

## Releases

### `phantoms`

| File | What | Source and licence |
|---|---|---|
| `cq500-ct-98-head-6.ovox` | Voxel phantom of a real adult head CT (0.625 mm, GE, 120 kV), deblurred, head holder stripped, source noise reduced; Olympus `.ovox` format | Derived from scan CT-98 of the CQ500 dataset (Chilamkurthy S. et al., "Deep learning algorithms for detection of critical findings in head CT scans: a retrospective study", *The Lancet* 2018;392:2388-2396; qure.ai). Licence **CC BY-NC-SA 4.0**; this derivative is shared under the same licence. |

### `atlases`

| File | What | Source and licence |
|---|---|---|
| `Atlas_MNI152.zip` | Arterial territory atlas, version 2, in MNI152 space (as published) | Liu C.-F., Hsu J., Xu X., Kim G., Sheppard S. M., Meier E. L., Miller M. I., Hillis A. E., Faria A. V., "Digital 3D Brain MRI Arterial Territories Atlas", *Scientific Data* 2023;10:74, https://doi.org/10.1038/s41597-022-01923-0. Distributed by the authors on NITRC (https://www.nitrc.org/projects/arterialatlas/) under an attribution licence. Unmodified copy. |
| `ArterialAtlasLables.txt` | The atlas's label list (file name as published) | As above. |

Please cite the source papers when you use these files.
