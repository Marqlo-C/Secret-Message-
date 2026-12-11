# Secret Message Encoder

A covert timing channel: it hides a secret message in the gaps between network packets, then tries to shape those gaps to look like real Skype traffic so an observer can't easily tell a message is there. Final project for ECS 132 (Probability and Statistical Modeling for Computer Science) at UC Davis, Spring 2025.

![Inter-packet delay histograms: real Skype traffic, the naive two-delay encoding, and the percentile encoding that resembles real traffic](docs/delay-histograms.png)

**Left:** real Skype traffic. **Middle:** a naive encoding (0 = 0.25 s, 1 = 0.75 s) that only ever uses two delays, which is easy to spot. **Right:** the percentile encoding, which draws 0s from the shortest 40% of real delays and 1s from the longest 40%, so its histogram looks much more like the real one.

## How it works

Alice sends Bob ordinary packets. Each bit of the secret message is encoded in how long she waits before releasing the next packet, while Eve watches the traffic in between. The message here is `"this is a secret message"`: 24 characters, or 192 bits.

| Section | What it does |
| --- | --- |
| 4.1 to 4.4 | Encode the message, measure baseline Skype delays, try the naive two-delay scheme |
| 4.5 to 4.7 | Split delays at the baseline median, then improve it with the percentile scheme |
| 5 | Simulate a real sender with a finite buffer and estimate the odds of overflow, underflow and success |
| 6 | Check how detectable the covert stream is with Q-Q plots and a CDF comparison against the baseline |

## Results: buffer simulation

Alice buffers *i* packets before she starts, in a buffer that holds *B* = 20, and sends a message of *m* bits. Each probability comes from 500 simulated runs:

| Packet timing | m | Best *i* | P(success) |
| --- | --- | --- | --- |
| Exponential, λ = 1 | 16 | 18 | 0.902 |
| Exponential, λ = 1 | 32 | 18 | 0.412 |
| Uniform (0, 1) | 16 | 18 | 0.174 |
| Uniform (0, 1) | 32 | 18 | 0.006 |

Longer messages fail far more often, and under uniform timing almost every failure is a buffer overflow. The full tables for every *i* are in the notebook.

## Is it detectable?

Section 6 compared the covert stream with real traffic using a Q-Q plot and the cumulative distribution (CDF) of the delays. The tested stream used the median-split scheme from Section 4.5, not the percentile scheme.

![CDF of inter-packet delays: the covert stream tracks real traffic up to about 0.1 s, then its tail stretches to 0.73 s while real traffic stops near 0.35 s](docs/cdf-baseline-vs-covert.png)

The two streams match closely for the shortest 60% or so of delays. Above about 0.1 s they split: the covert stream's longest gaps reach 0.73 s, roughly twice the 0.35 s maximum in real traffic. An observer looking at the slow end of the distribution could tell them apart. The percentile scheme was designed to fix this by drawing every delay from the range real traffic actually uses, but it wasn't put through the same test.

## Run it

**Notebook:** open `ECS132_Project_Spring_2025.ipynb` in Jupyter or VS Code and run the cells from top to bottom. You need `numpy`, `pandas`, `matplotlib` and `statsmodels`.

**Command line:** a standalone version of the buffer simulation asks for the timing distribution, message length and starting buffer size, then prints the three probabilities:

```bash
python "Project FIles/real_implementation_code.py"
```

> **Path note:** the folder is named `Project FIles` (capital I), but the notebook refers to `Project Files`. On a case-sensitive file system (Linux), rename the folder or update those paths before running the notebook.

## Repository layout

| Path | Contents |
| --- | --- |
| `ECS132_Project_Spring_2025.ipynb` | The full project: code, answers and figures |
| `Project FIles/` | Standalone simulation script, the encoded message bits, both covert traffic CSVs, and the saved project figures |
| `Data/Traffic_data_orig.csv` | Baseline Skype packet timestamps |
| `Data/` (other files) | Course datasets that ship with the assignment; the project does not use them |
| `Figures/` | Course diagrams from the assignment; a few appear in the notebook's background sections |
| `docs/` | Images used in this README |
