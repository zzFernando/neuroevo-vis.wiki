In this tutorial, a genetic algorithm evolves a small neural network that balances a pole on a cart. You will record the run, open it, and see what the map adds to the fitness curve. It takes a few minutes on a laptop.

## 1. Install

```bash
pip install neuroevo-vis "gymnasium>=1.0,<2"
```

## 2. Record the run

Download [record_cartpole.py](https://github.com/zzFernando/neuroevo-vis/blob/main/examples/record_cartpole.py) and run it:

```bash
curl -O https://raw.githubusercontent.com/zzFernando/neuroevo-vis/main/examples/record_cartpole.py
python record_cartpole.py
```

The script writes the folder `cartpole-run`. The experiment is deliberately simple:

| | |
|---|---|
| Task | `CartPole-v1` of [Gymnasium](https://gymnasium.farama.org/environments/classic_control/cart_pole/), at most 500 steps per episode |
| Individual | a 4 → 8 → 2 network without biases, 48 weights |
| Fitness | mean return of 3 episodes, the same for all individuals of a generation |
| Algorithm | 50 individuals, 30 generations; each child is a mutated copy of one of the 10 best |

Only three parts of the script concern neuroevo-vis:

```python
recorder = RunRecorder(id="cartpole_ga_42", ...)      # before the loop

recorder.log(population, fitness, parents)            # once per generation

recorder.save("cartpole-run")                         # at the end
```

`population` has one flattened network per row, and `parents` holds the row of each individual's parent in the previous generation (`None` in the first).

## 3. Open it

```bash
neuroevo-vis view cartpole-run
```

<img src="https://raw.githubusercontent.com/zzFernando/neuroevo-vis/main/.github/assets/cartpole.jpg" alt="Joint map of the CartPole run: the first generations in purple at the top right, later generations in green and yellow in several separate groups, with streamlines between them">

The numbers and the image below come from one execution. Your map may look different, because UMAP is sensitive to library versions and platforms.

## 4. Read it

**The best fitness says almost nothing here.** One individual of the first generation already reached the maximum of 500, and the best fitness stayed there until the end.

**The mean fitness shows that the population improved**, from 55 in the first generation to 459 in the last. The number of individuals at the maximum rose from 1 to 45 of 50.

**The map shows that the population kept moving.** The first generations (purple) share one region. Later generations occupy other regions, and the last one is divided among several groups, although most of its individuals have the same fitness.

**Movement is not progress.** From generation 3 on, every generation had at least 10 individuals at the maximum, so all 10 parents were tied and selection could no longer tell them apart. A plausible explanation for the later movement is that mutations accumulate among networks that already solve the task. The mean norm of the weight vectors, which grew from 0.69 to 4.18, is close to the value of about 3.8 expected from mutations alone. A run without selection would be needed to test this explanation.

Try this in the viewer:

1. Press the space bar to play the generations.
2. Set **Point colour** to **Fitness**. The first region is mostly blue (lower ranks), and orange (the top 30%) appears in several separate regions.
3. Choose **Best of generation**, then turn on **Recorded ancestry** to draw the ancestors of that individual.

## 5. What not to conclude

- Separate groups in the map do not prove that the networks behave differently. The map compares weights, and different weights can produce the same behaviour.
- The streamlines are not the paths of individuals. For descent, use the recorded ancestry.
- This is one run with one seed. It illustrates the tool and does not support claims about the algorithm.

See [Reading the map](Reading-the-Map) for the reasons.

## 6. Change the experiment

Edit the constants at the top of the script, for example `SIGMA` (the size of the mutation), change the `id`, and record again with another `--out` folder. Each run has its own map, so compare how the populations behave, not where they are.

To record your own code, continue with [Recording a run](Recording-a-Run).
