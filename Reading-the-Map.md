Read the streamlines as a wind map. They show where the population moved on average in each region, not the path of each network.

## How the map is made

1. **Projection.** One UMAP is fitted to the raw weights of all individuals of all generations, so every generation shares the same map.
2. **Pairing.** Optimal transport pairs the individuals of each generation with those of the next, minimising the total squared distance in the map.
3. **Streamlines.** The displacements of the pairs are averaged by region and drawn as lines, from earlier to later generations.

The steps and their parameters are specified in the [method](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/method.md).

## What you can read

- which regions of the map the population occupied, and when;
- the average direction of the movement in a region;
- where individuals of high or low fitness are located, with the colour by fitness.

## What you cannot conclude

| Tempting reading | Why it does not hold |
|---|---|
| A line is the path of one network | Lines summarise many individuals and transitions |
| Paired individuals are parent and child | Pairs are formed by proximity in the map, not by descent |
| Two maps can be overlaid or subtracted | Each run has its own UMAP; positions, distances and directions are not comparable between runs |
| A direction in the map is a direction in weight space | The map is a nonlinear projection |
| A region without a clear direction is static | The average may cancel movements in different directions |

A recorded parent, when the run has one, is shown for the selected individual. It is not used to draw the streamlines.

## Before relying on a pattern

- Repeat the experiment with other seeds, and look for the same behaviour rather than the same shape.
- Check the fitness curve: the map does not show whether the search improved.
- Report the versions used. The UMAP result can change between environments, as explained in [Troubleshooting and FAQ](Troubleshooting-and-FAQ#the-map-changed-on-another-computer).
