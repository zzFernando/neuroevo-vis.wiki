Copy the entries below into your `.bib` file. They use `\url`, which needs the LaTeX package `url` or `hyperref`.

## Software

```bibtex
@misc{neuroevovis,
  author       = {da Silveira, Fernando Souza},
  title        = {{neuroevo-vis}: interactive viewer of projected population redistribution fields for neuroevolution runs},
  year         = {2026},
  howpublished = {\url{https://github.com/zzFernando/neuroevo-vis}},
  note         = {Version 1.0.80}
}
```

Replace the version with the one you used (`pip show neuroevo-vis`). For other formats, use **Cite this repository** on the [repository page](https://github.com/zzFernando/neuroevo-vis).

## Data

The recorded runs shown at [kavinsky.net/neuroevo-vis](https://kavinsky.net/neuroevo-vis) come from this dataset (CC BY 4.0; the MNIST files it includes remain under their original terms):

```bibtex
@misc{neuroevovisdata,
  author       = {da Silveira, Fernando Souza},
  title        = {{Beyond Fitness Curves}: input runs and scaling embeddings for the {MSc} dissertation},
  year         = {2026},
  howpublished = {Zenodo, \url{https://doi.org/10.5281/zenodo.24443810}},
  note         = {Data set, version v1},
  doi          = {10.5281/zenodo.24443810}
}
```

The viewer reads the MNIST networks from a second dataset, [neuroevo-vis-weights](https://huggingface.co/datasets/zzfernando/neuroevo-vis-weights) on Hugging Face. It holds the same weights quantised to 8 bits, for display. For any analysis, use and cite the Zenodo dataset, which holds the full-precision populations.

## Method

The method was developed in the master's dissertation *Beyond Fitness Curves: Visualizing Neuroevolutionary Search through Projected Population Redistribution Fields* (UFRGS/PPGC, 2026). Its reference will be added here when the repository record is available.

## License

The software is distributed under the [MIT license](https://github.com/zzFernando/neuroevo-vis/blob/main/LICENSE).
