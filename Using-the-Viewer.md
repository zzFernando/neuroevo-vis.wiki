The same viewer is available in two places:

| | `neuroevo-vis view` | [kavinsky.net/neuroevo-vis](https://kavinsky.net/neuroevo-vis) |
|---|---|---|
| Your own runs | yes | yes |
| Works offline | yes | no |
| Published runs of the dissertation | no | yes |
| Comparison of two runs | no | yes |

## Opening a run

- `neuroevo-vis view FOLDER` opens a recorded or a built run.
- **Open run** and **Open folder** read a *built* run from disk (the output of `neuroevo-vis build`). Select the JSON together with its side files, or the folder that holds them. You can also drop the files onto the page.

The files are read in the browser and are not uploaded.

## The map

Each marker is one individual. The highlighted markers belong to the current generation, and the lines show the regional movement of the population. See [Reading the map](Reading-the-Map) before drawing conclusions.

| Control | Effect |
|---|---|
| Generation bar | moves through the generations; the space bar plays and pauses, and the arrow keys step |
| Point colour | by generation, or by fitness rank over the whole run |
| Period | streamlines of the whole run, or of its early, middle or late transitions |
| Markers | **Hexagons** separates overlapping individuals; **Original** shows the UMAP positions |
| Streamlines | shows or hides the lines |

## Individuals

Click a marker, enter an individual number, or use **Best of generation** and **Worst of generation**. The panel shows the fitness, the rank in the generation and in the run, and the parent when it was recorded. For the supported networks it also shows the network and its decision map, or the MNIST filters, accuracy and confusion matrix.

<img src="https://raw.githubusercontent.com/zzFernando/neuroevo-vis/main/.github/assets/individual.jpg" alt="An MNIST individual selected on the map, with its filters and output weights in a side panel">

## Comparing two runs

On the website, **Compare** shows two runs at the same relative generation. Each run has its own map, so compare the behaviour within each map, not the positions between them.

<img src="https://raw.githubusercontent.com/zzFernando/neuroevo-vis/main/.github/assets/compare.jpg" alt="Comparison mode with two runs side by side">

## Export and links

- **Export** saves the map as SVG or as a high-resolution PNG, with the current period, generation and theme.
- **Copy link** copies an address that restores the current view. A run opened from disk cannot be shared this way, and a link made by `neuroevo-vis view` works only on your computer while the command is running.

To share your own run by link, host the built files on a server that allows cross-origin reads and open the viewer with `#url=`. See [Section 3.2 of the run format](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/run-format.md#32-opening-a-built-run).
