Two optional adapters record experiments written with [evosax](https://github.com/RobertTLange/evosax) and [EvoTorch](https://github.com/nnaisense/evotorch). They are available from version 1.0.80 and are tested on Python 3.12.

## evosax

```bash
pip install 'neuroevo-vis[evosax]'
```

Wrap your strategy in an `EvosaxRecorder` and call `recorder.tell` where you called `strategy.tell`. The arguments and the returned values are the same.

```python
from neuroevo_vis.adapters.evosax import EvosaxRecorder

recorder = EvosaxRecorder(
    strategy,
    config={"population_size": 16, "sigma": 0.25},
    id="evosax_run",
    title="My evosax run",
    seed=42,
    fitness_name="loss",
    direction="minimize",
)

for _ in range(generations):
    key, ask_key, tell_key = jax.random.split(key, 3)
    population, state = strategy.ask(ask_key, state, params)
    fitness = evaluate(population)
    state, metrics = recorder.tell(tell_key, population, fitness, state, params)

recorder.save("evosax-run")
```

- Call `recorder.tell` in a regular Python loop. It cannot run inside `jit`, `scan` or other JAX transformations.
- Pass the population as a flat array of shape `N x d`.
- Set `direction` according to the values you pass as fitness.

Complete example: [record_evosax.py](https://github.com/zzFernando/neuroevo-vis/blob/main/examples/record_evosax.py) (OpenES on the sphere objective).

## EvoTorch

```bash
pip install 'neuroevo-vis[evotorch]'
```

Call `record_evotorch` in place of `searcher.run`. The direction is read from the problem.

```python
from neuroevo_vis.adapters.evotorch import record_evotorch

record_evotorch(
    searcher,
    "evotorch-run",
    generations=100,
    config={"popsize": 16, "stdev_init": 0.25},
    id="evotorch_run",
    title="My EvoTorch run",
    seed=42,
    fitness_name="loss",
)
```

- The problem must have a single objective.
- Each step of the searcher must evaluate the population exactly once, in one batch. Other searchers are rejected with an error.

Complete example: [record_evotorch.py](https://github.com/zzFernando/neuroevo-vis/blob/main/examples/record_evotorch.py) (CMA-ES on the sphere objective).

## Open the result

```bash
neuroevo-vis view evosax-run      # or evotorch-run
```

Recording of parents and the exact scope are described in [recording-adapters.md](https://github.com/zzFernando/neuroevo-vis/blob/main/docs/recording-adapters.md). For other libraries, use the [recorder](Recording-a-Run) in your evolution loop.
