`RunRecorder` stores the population and the fitness of each generation while your experiment runs. If you use evosax or EvoTorch, see the [ready-made adapters](evosax-and-EvoTorch).

## The recorder

Create it before the evolution loop, call `log` once per generation, and call `save` at the end.

```python
from neuroevo_vis.record import RunRecorder

recorder = RunRecorder(
    id="my_run_42",
    title="My experiment",
    algorithm={"name": "my_algorithm", "config": {"population_size": 50, "sigma": 0.1}},
    seed=42,
    fitness_name="mean episode return",
    direction="maximize",
)

for generation in range(generations):
    population = ...          # array of shape N x d, one flat weight vector per row
    fitness = ...             # N numbers, in the same order as the rows
    recorder.log(population, fitness)

recorder.save("recorded-run")
```

The ellipses stand for your own code.

| Argument | Meaning |
|---|---|
| `id` | short identifier, used in file names: lowercase letters, digits, `_` and `-`, at most 64 characters, starting with a letter or digit |
| `title` | name shown in the viewer |
| `algorithm` | `name`, and optionally `config` with the hyperparameters |
| `seed` | seed of the run, an integer of at least 0 |
| `fitness_name` | what the fitness measures |
| `direction` | `"maximize"` or `"minimize"` |
| `task`, `description` | optional labels |
| `network`, `dataset` | optional; see [Showing the network](#showing-the-network) |

## Rules to follow

- **Log the evaluated population.** Weights and fitness must describe the same individuals, in the same order.
- **Log the whole population**, not only the survivors or the elite.
- **Flatten the weights** of each network into one vector, always in the same order.
- **Record at least 4 generations.** With fewer than 16, one or more of the early, middle and late periods are too short for the stability analysis, and `validate` prints a warning.
- **Do not log `NaN` or infinite values.** They are rejected.

The recorder keeps all generations in memory until `save`.

## Recording parents

If each individual comes from a single parent, pass the row of that parent in the previous generation. The viewer can then show the recorded ancestry of an individual.

```python
recorder.log(population, fitness, parents=parent_rows)   # omit parents in the first generation
```

Pass parents in every generation after the first, or in none. Omit them for algorithms that sample from a distribution, such as OpenES and CMA-ES.

## Showing the network

The viewer always shows the map, the fitness and the rank of an individual. It also draws the network itself for two architectures, both without biases: `[2, 16, 1]` for two-dimensional classification and `[784, h, 10]`, with `h` equal to 4 or 16, for MNIST. The `network` and `dataset` blocks are described in [Section 2.2 of the run format](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/run-format.md#22-the-manifest-runjson).

## Without Python

Any program can write the two files directly. See the [run format](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/run-format.md), and check the result with `neuroevo-vis validate`.
