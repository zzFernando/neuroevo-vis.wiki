## 1. Install

neuroevo-vis requires Python 3.11 to 3.14.

```bash
pip install neuroevo-vis
neuroevo-vis --help
```

With [uv](https://docs.astral.sh/uv/), the command also runs without an installation: `uvx neuroevo-vis --help`.

## 2. Record a run

Save this example as `quick.py`. It minimises the sphere objective by sampling Gaussian perturbations of the current elite, and records every generation.

```python
import numpy as np
from neuroevo_vis.record import RunRecorder

rng = np.random.default_rng(42)
elite = np.ones(6)
recorder = RunRecorder(
    id="sphere_es_42",
    title="Sphere objective, evolution strategy",
    algorithm={"name": "example_es"},
    seed=42,
    fitness_name="sum of squared coordinates",
    direction="minimize",
)
for _ in range(20):
    population = elite + rng.normal(scale=0.25, size=(12, elite.size))
    population[0] = elite
    scores = np.sum(population**2, axis=1)
    recorder.log(population, scores)
    elite = population[scores.argmin()]
recorder.save("recorded-run")
```

```bash
python quick.py
```

The folder `recorded-run` now holds `run.json` (the description of the run) and `run.npz` (weights and fitness).

## 3. Open it

```bash
neuroevo-vis view recorded-run
```

The command checks the run, computes its field and opens the viewer in the browser. The page and the run are served from your computer; nothing is uploaded. Press Ctrl+C in the terminal to stop.

## Keep the result

`view` discards the computed files when it stops. To keep them, run the steps separately:

```bash
neuroevo-vis validate recorded-run          # checks the files and lists every problem
neuroevo-vis build recorded-run --out out   # computes the field and writes out/
neuroevo-vis view out                       # opens the computed run
```

On a machine without a browser, such as a cluster node, run `build` there, copy the `out` folder to your computer and run `view` on it.

## Next steps

- [CartPole tutorial](CartPole-Tutorial), a complete example
- [Recording a run](Recording-a-Run) from your own code
- [Reading the map](Reading-the-Map)
