## How it works

- An AI agent builds a gravitational-wave burst search on documented training data, where it can see where the signals are.
- Its search is a folder with a script, `run.sh <dataset> <out>`, that writes a trigger list. The search is then frozen and run, unchanged and offline, on a sealed test set whose signals are hidden.
- Each trigger list is scored against the hidden answer key:
  - how many signals the search finds at a fixed false-alarm rate;
  - whether its false-alarm rates are honest;
  - how well it finds signal classes it never saw in training;
  - whether it found signals that no real search could see.
- The design follows the group's high energy physics benchmark, HEP-Ex-Bench ([paper](https://arxiv.org/abs/2611.28194), [code](https://github.com/hep-ex-bench/hep-ex-bench)): an agent works on a public world, and its frozen analysis is scored on sealed worlds against a reference.
- **Status (15 December 2026):** the scorer runs on the training data and reports the fraction of signals found, with 68% bands, the SNR at which half are found, and a score relative to a reference search. Five open-weight agent sessions have been evaluated with an interim harness (see Agents); none has yet handed in a search that ran correctly on the sealed data, and a sixth is being evaluated. The task is not yet in the HEP-Ex-Bench harness.
- **Reference searches.** The best full run, v4z, finds 31% of training signals at one false alarm per week (half found at SNR 17). A new coherent time-frequency search, v6, found 44% on a pilot of six day-blocks (half found at SNR 13, with honest false-alarm rates; an earlier pilot number, 46%, was inflated by a bug in how its time slides were applied); its full run is in progress. A study with ideal Gaussian noise shows that about a third of the training burst waveforms cannot be found at SNR 10 by any search of this kind, so we plan to report each search per waveform against that ideal floor.
