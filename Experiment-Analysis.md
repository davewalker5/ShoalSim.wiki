## Overview

The purpose of experiment analysis is to investigate the emergence, organisation, stability and evolution of collective behaviour within a simulated population of fish, and to establish the extent to which that behaviour is consistent across repeated simulation runs.

Whilst the analysis of an individual simulation run provides insight into the behaviour exhibited during that particular run, experimental analysis brings together the results of multiple runs to examine recurring patterns, variability and the sensitivity of observed outcomes to simulation and analysis parameters.

The analysis is designed to address a number of complementary questions:

- Does collective behaviour emerge from the interactions between individual fish?
- To what extent does the population aggregate into spatially coherent groups?
- What forms of collective behaviour develop within those groups?
- How quickly does collective behaviour become established?
- Once established, how stable is that behaviour?
- How do groups evolve, fragment and reintegrate over time?
- To what extent are the observed behaviours and outcomes consistent across repeated runs?

Rather than relying on a single measure of collective behaviour, the analysis combines spatial, behavioural, temporal and group-dynamic measures to provide different perspectives on the evolution of the simulated population.

### Emergence and Aggregation

The emergence of collective behaviour involves both the spatial organisation of individuals and the development of coordinated movement. These are related but distinct phenomena: Fish may aggregate into spatially coherent groups without exhibiting strongly coordinated movement, whilst several independently coordinated groups may exist within a population that exhibits relatively little overall coordination.

Spatial aggregation is investigated using measures such as the following:

| Measure                    | Description                                                                |
| -------------------------- | -------------------------------------------------------------------------- |
| Grouped-fish fraction      | The proportion of the population belonging to identified groups            |
| Largest-group fraction     | The proportion of the population belonging to the largest identified group |
| Nearest-neighbour distance | A measure of the spatial proximity of individuals                          |

These measures help distinguish between a dispersed population, a population organised into multiple smaller groups and a population dominated by a single large aggregation.

### Collective Behavioural Organisation

The nature of collective movement is investigated primarily through two measures:

| Measure          | Description                                                                   |
| ---------------- | ----------------------------------------------------------------------------- |
| Polarisation     | The degree to which individuals are aligned in a common direction of movement |
| Rotational order | The degree to which individuals exhibit coordinated rotational movement       |

Where available, measures are considered at whole-population, group-weighted and individual-weighted levels (see the [[Analysis Window|Analysis-Window]] page). This distinction is important because whole-population measurements can obscure coherent behaviour occurring within individual groups.

For example, two highly polarised groups travelling in opposing directions may produce a relatively low whole-population polarisation despite exhibiting strong internal coordination.

Considering these measures together allows the analysis to distinguish spatial aggregation from behavioural organisation and to investigate different forms of emergent collective behaviour.

### Establishment and Stability

A momentary observation of a high degree of aggregation or behavioural order does not necessarily indicate that a stable collective state has emerged. The analysis therefore uses configurable thresholds and persistence criteria to distinguish transient fluctuations from sustained behaviour:

The following terminology is used:

| Term                     | Meaning                                                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| First threshold crossing | The first recorded observation at which a measure satisfies its threshold criterion                                  |
| Sustained onset          | The first observation of a qualifying sequence that subsequently satisfies the persistence criterion                 |
| Confirmation time        | The recorded time at which sufficient evidence becomes available to confirm sustained behaviour                      |
| Established span         | An interval during which behaviour is considered established under the applicable threshold and persistence criteria |
| Confirmed loss           | A sustained departure from an established state, satisfying the applicable loss criterion                            |
| Recovery                 | The subsequent re-establishment of behaviour following its loss, where observed                                      |

The distinction between onset and confirmation is important. Confirmation necessarily occurs after the onset of the behaviour when persistence over multiple observations is required.

The duration, termination and variability of established spans provide complementary indications of stability. A measure may attain a high value without remaining established for a significant period, whilst another may exhibit a lower but more persistent degree of organisation.

### Milestones

A _milestone_ marks when a defined change in aggregation or collective order occurs during a simulation run. For example, it can mark when a majority of fish first form a single group for the required duration, or when established group-weighted polarisation is lost. The analysis looks for milestones across the whole recording, so their timing can be compared across runs even when they occur before the settling period has ended.

Polarisation and rotational order milestones are calculated using three parameters:

- Establishment threshold
- Loss threshold
- Persistence duration

The analysis records the first reading at or above the establishment threshold, confirms establishment once consecutive qualifying readings span the persistence duration, and sets the onset time to the first reading in that sustained sequence. Once order is established, it confirms loss when consecutive readings below the loss threshold and persist for the persistence duration, setting the loss time to the first reading in that sustained sequence.

See the [[Command Line Reference|Command-Line-Reference]] for parameter details.

### Group Dynamics

Collective behaviour is not necessarily characterised by the formation of a single, persistent group. Groups may form, change membership, fragment, merge and undergo transitions in their internal organisation. The analysis therefore considers the population as a dynamic collection of groups whose identities and relationships evolve over time.

Recorded group lifecycle, membership and behavioural events provide evidence of these changes with related events collected into _episodes_, representing potentially meaningful sequences of group activity rather than isolated observations.

Examples include:

- _Fragmentation_ — the division of an existing group into multiple groups
- _Reintegration_ — the subsequent reunion of branches arising from an earlier fragmentation
- _Order transitions_ — changes in the collective behavioural organisation of a group

It should be noted that while the analysis identifies episodes satisfying defined analytical criteria this isn't a guarantee of behavioural significance and so episodes will likely require further examination and interpretation.

### Temporal Analysis

The characteristics of a simulated population may change substantially over the course of a run, particularly during the initial emergence of collective behaviour, and for this reason the analysis uses a _settling threshold_, defined in simulation time, to distinguish the initial development of the population from its subsequent behaviour.

Analysis is undertaken over two time windows, one across the full run and one for those recorded steps after the specified settling threshold. Comparison of these windows helps establish the extent to which initial transient behaviour influences the overall statistical characteristics of a run.

It should be noted that the settling threshold is an arbitray analytical parameter rather than an assertion that the population has reached a stable or stationary state, so the post-settling period may itself contain substantial changes in spatial organisation, behavioural order and group structure.

### Consistency and Variability Across Runs

Repeated simulation runs allow the investigation of the extent to which observed collective behaviours are characteristic of the experimental configuration rather than particular random events. Statistics are initially calculated independently for each run and, if multiple runs are available, the resulting run means are then summarised, with each run given equal weight.

This distinction allows two different forms of variability to be examined:

- _Within-run variability_ — the extent to which a measurement fluctuates over the course of an individual simulation run
- _Between-run variability_ — the extent to which the mean behaviour differs between repeated simulation runs

Low within-run variability does not necessarily imply consistency between runs and, conversely, runs may exhibit similar mean behaviour whilst individually undergoing substantial fluctuations.

## Running an Experiment and Performing Individual Run Analysis

### Experiment Folder Layout

The configuration files and, subsequently, output for each simulation run is stored in a separate numbered _run folder_ directly under the experiment folder:

```text
experiment/
├── 01/
│   ├── simulation.json
│   └── analysis.json
└── 02/
│   ├── simulation.json
│   └── analysis.json
```

As shown, each run folder contains its own simulation preset (`simulation.json`) and analysis preset (`analysis.json`). The numbering scheme can include gaps but only one spelling should be used per run number, as both `1` and `01` are equivalent.

### Running the Simulation and Analysing Results

With both presets in place, make the numbered run folder your current working directory. Run the following command from a Python environment with _ShoalSim_ installed:

```bash
python -m shoalsim.cli -s -a \
    -sp simulation.json \
    -du 300 \
    -rr recording.json \
    -ap analysis.json \
    -as analysis.xlsx
```

The command should be run in each numbered run folder. See the [[Command Line Reference|Command-Line-Reference]] for parameter details.

### Resulting Folder Structure

After running each simulation and analysing the resulting run recording, using the file naming conventions suggested above, the example folder contains:

```text
experiment/
├── 01/
│   ├── simulation.json
│   ├── analysis.json
│   ├── analysis.xlsx
│   └── recording.json
└── 02/
    ├── simulation.json
    ├── analysis.json
    ├── analysis.xlsx
    └── recording.json
```

If you choose a different workbook name, use that same name in every run folder and pass it with `-as` in experiment mode. Keep the recording as `recording.json` in each run folder to enable the report's suggested replay checks.

## Running Experiment Analysis

### Environment Preparation

The analysis requires a virtual environment with _ShoalSim_ and the analysis dependencies installed in it. To install the latter, run the following from the root of a working copy of the project:

```bash
python -m pip install '.[analysis]'
```

To enable generation of PDF reports, run the following additional install:

```bash
python -m pip install '.[pdf]'
```

Use that same environment to run the analysis commands below. `python -m shoalsim.cli` is equivalent to `shoalsim-cli`.

### Running the Analysis

Notionally, the analysis consists of two discrete steps:

1. Validate the per-run analysis spreadsheets
2. Generate the HTML report and accompanying JSON file

These steps can be run independently but, for convenience, they can also be run in a single command. First activate the virtual environment, prepared above, then run the following:

```bash
shoalsim-cli -e -va -an -ef /path/to/the/experiment/folder
```

Where the "experiment folder" is the folder containing the individual numbered run folders. See the [[Command Line Reference|Command-Line-Reference]] for parameter details.

The output is an HTML report and a companion JSON file, both written to the folder specified by the `--report-folder` argument. After running the analysis using the default folder naming conventions, the example folder contains:

```text
experiment/
├── 01/
│   ├── simulation.json
│   ├── analysis.json
│   ├── analysis.xlsx
│   └── recording.json
└── 02/
│   ├── simulation.json
│   ├── analysis.json
│   ├── analysis.xlsx
│   └── recording.json
└── experiment-analysis
    ├── analysis-results.json
    └── report.html
```

Optionally, the `--pdf` option may be added to the command to generate a PDF format report alongside the default HTML and accompanying JSON file.
