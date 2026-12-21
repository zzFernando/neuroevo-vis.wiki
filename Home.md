<img src="https://raw.githubusercontent.com/zzFernando/neuroevo-vis/main/.github/assets/logo.png" width="88" align="right" alt="neuroevo-vis logo">

**neuroevo-vis** shows how a neuroevolution population moves through weight space. It places every individual of every generation in one shared map (a joint UMAP of the raw weights), pairs consecutive generations by optimal transport, and draws where the population moved on average in each region.

It has two parts: a Python package that records and processes a run, and a viewer that opens in the browser. The package includes the viewer, so everything can run offline.

<img src="https://raw.githubusercontent.com/zzFernando/neuroevo-vis/main/.github/assets/overview.jpg" alt="The viewer with a Make Moons run: run controls, joint map with streamlines and generation bar">

## Start here

| I want to | Page |
|---|---|
| install the tool and see a first result | [Getting started](Getting-Started) |
| follow a complete example on a control task | [CartPole tutorial](CartPole-Tutorial) |
| record my own experiment | [Recording a run](Recording-a-Run) |
| record an evosax or EvoTorch experiment | [evosax and EvoTorch](evosax-and-EvoTorch) |
| learn the controls of the viewer | [Using the viewer](Using-the-Viewer) |
| interpret the map correctly | [Reading the map](Reading-the-Map) |
| solve a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| cite the tool or the data | [Citing](Citing) |

To look at existing runs without installing anything, open the [published runs](https://kavinsky.net/neuroevo-vis).

## Is it suitable for my experiment?

The tool accepts a run when:

- every individual is a vector of real numbers, and all vectors have the same length;
- every generation has the same number of individuals, and all of them are recorded;
- fitness is one number per individual.

Methods with variable topology (such as NEAT), populations of variable size and multi-objective fitness are not supported.

## Reference documentation

This wiki is a user guide. The specifications are kept in the repository, where they are versioned with the code: the [method](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/method.md), the [run format](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/run-format.md) and the [development guide](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/development.md). If the wiki and those documents disagree, the documents prevail.
