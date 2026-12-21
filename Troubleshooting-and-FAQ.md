## Problems

### `pip` finds no compatible version

Check `python --version`. The package requires Python 3.11 to 3.14. With uv, `uv venv -p 3.12` creates an environment with a suitable version.

### `validate` reports errors

Each line starts with a code, such as `V12`, and names the file and the problem. The [validation rules](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/run-format.md#3-validation-rules) list all codes. Errors (`V`) stop the build; warnings (`W`) do not.

| Code | Meaning | What to do |
|---|---|---|
| V5 | invalid `id` | use lowercase letters, digits, `_` and `-` |
| V12 | `NaN` or infinite values | find the individual named in the message |
| V13 | fewer than 4 generations | record a longer run |
| V15 | too few points for UMAP | record more than 15 individuals in total (default settings) |
| W1, W2 | short run | the map works, but some periods have no stability analysis |

### The build is slow or runs out of memory

The build holds the weights of all individuals of all generations in memory. The published MNIST runs, with 80 generations, 50 individuals and 12,704 weights, take several minutes. The cost of larger runs has not been measured yet ([issue #225](https://github.com/zzFernando/neuroevo-vis/issues/225)). The first build in a new environment also takes longer, because Numba compiles the UMAP routines.

### The browser asks for access to the local network

This happens only with `--viewer`, when a website reads the run from your computer. Allow it, or omit `--viewer` to use the viewer of the package.

### The page stopped loading

`neuroevo-vis view` must keep running while you use the page. After Ctrl+C, run it again and use the new address.

### The map changed on another computer

UMAP is sensitive to small numerical differences between library versions and platforms, so the same run can produce a different map even with the same seed. Keep the output of `neuroevo-vis build` with your results, since it stores the computed map. Measurements are in the [development guide](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/development.md#the-command-in-detail).

## Questions

### Is my data uploaded?

No. The files are read by your browser from your computer.

### Does it support NEAT?

No. All individuals must have the same number of weights. The same applies to any method that changes the topology during the search.

### Can I use it for reinforcement learning?

Yes, if the policy has a fixed number of weights and the fitness is one number, such as the episode return. The viewer shows the map, the fitness and the rank, but does not draw the policy network. See the [CartPole tutorial](CartPole-Tutorial).

### Does it have to be neuroevolution?

The computation only needs real-valued vectors of fixed length and a scalar fitness. The method was developed and evaluated for neural network weights.

### Where do I report a problem?

Open an [issue](https://github.com/zzFernando/neuroevo-vis/issues) with the command, the complete output, the Python version and the output of `pip show neuroevo-vis`.
