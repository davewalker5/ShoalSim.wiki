Experiment-level analysis brings together the results of multiple simulation runs, summarising and organising the data to reduce the volume of information requiring manual interpretation.

This guide uses the quantitative analysis report (`report.html`) to identify recurring patterns, understand differences between runs and choose what to investigate in replay. _ShoalSim_ can also generate a [rule-based interpretation](#automated-interpretation) (`interpretation.html`) from the same analysis results.

See the [[Experiment Analysis|Experiment-Analysis]] page for background information and definitions. The worked examples use the baseline experiment `001-baseline`. Its five 300 s runs use a simulation step of 0.05 s and record every 10 steps, giving a sample interval of 0.5 s. The analysis uses a settling threshold of 120 s.

## Validity of the Results

Before interpreting the results, confirm that the runs provide a valid basis for comparison by checking the _Sources and validation_ section at the end of the report:

- Check that all expected runs are represented
- Review any workbook validation warnings
- Check that recording coverage and sampling intervals are consistent
- Review the settings and coverage differences, ensuring that differences in simulation and analysis parameters are intentional

### Worked Example

_Observation:_ All five runs have a recording duration of 300 s, a sampling interval of 0.5 s and identical export schema and metrics versions with no workbook validation warnings and the only reported settings difference being the random seed.

_Interpretation:_ The runs provide a consistent basis for describing how behaviour varies across the five seeds under the same simulation and analysis conditions.

## Spatial Aggregation

Refer to the _Emergence, aggregation and stability_ section, particularly the grouped-fish fraction and largest-group fraction:

- Does spatial aggregation become established in each run?
- How quickly does aggregation become established?
- Is aggregation sustained or subject to interruptions?
- Does the population become dominated by a single large group?

The grouped-fish fraction measures how much of the population belongs to groups. The largest-group fraction measures how much belongs to the largest group at each sample. Interpret the two measures together.

| Observation                                                                                                   | Interpretation                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| At the final sample, the grouped-fish fraction is below the aggregation threshold                             | The final sample falls below the aggregation criterion. If more than half the fish are ungrouped, the population is relatively dispersed. |
| The grouped-fish fraction meets its threshold and the largest-group fraction is below the dominance threshold | Fish are aggregated across several groups, with no group large enough to meet the dominance criterion.                                    |
| Both fractions meet their respective thresholds                                                               | Much of the population is concentrated in one dominant group.                                                                             |
| The drop that led to a confirmed loss of dominance began during an established aggregation span               | The largest group began to lose its dominance while much of the population was still grouped.                                             |

Look for consistency in both the timing and nature of aggregation across runs.

### Worked Example

_Observation:_ In run 02, the grouped-fish fraction becomes established at 3.5 s, whereas the largest-group fraction does not become established until 243 s.

_Interpretation:_ Most fish belong to detected groups early in the run. At 243 s, the largest-group fraction begins the first span that meets the dominance threshold of half the population for the required duration. Dominance is confirmed at 245 s, and the span continues to the end of the recording.

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/baseline-02-grouped-fish-fraction.png"
       alt="The grouped-fish fraction indicates the extent to which the population remains aggregated, irrespective of how fish are distributed between groups"
       width="100%">
  <br>
  <em>The grouped-fish fraction indicates the extent to which the population remains aggregated, irrespective of how fish are distributed between groups</em>
</p>

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/baseline-02-largest-group-size.png"
       alt="Changes in the size of the largest group provide an indication of the development and persistence of a dominant group"
       width="100%">
  <br>
  <em>Changes in the size of the largest group provide an indication of the development and persistence of a dominant group</em>
</p>

_Further investigation:_ Compare the grouped-fish fraction and largest-group size between the two milestones. With the population fixed at 100 fish, a largest group of 50 fish corresponds to the dominance threshold. Follow the group IDs during the later span to check whether the same group remains dominant, and use the recording to check whether the same fish stay together.

## Emergence and Establishment

Refer to the group-weighted polarisation and rotational order subsections of _Emergence, aggregation and stability_:

- Which forms of collective order become established?
- How quickly does each become established?
- Does establishment occur consistently across runs?
- Does behavioural establishment precede or follow the formation of a dominant group?

Using group-weighted polarisation and rotational order at each recorded step, where both values are available and interpret the values together. A value is high at or above the establishment threshold and low below the loss threshold:

| Observation                             | Interpretation                                                              |
| --------------------------------------- | --------------------------------------------------------------------------- |
| High polarisation, low rotational order | Predominantly aligned collective movement                                   |
| Low polarisation, high rotational order | Predominantly rotational collective movement (milling)                      |
| Low polarisation, low rotational order  | Limited evidence of either form of collective order                         |
| High values for both measures           | Potentially more complex or mixed behaviour requiring further investigation |

If either value is at or above the loss threshold and below the establishment threshold, the combination is classed as intermediate. The automated report identifies the most frequent classification within each run.

Experiment-level analysis uses the establishment and loss thresholds and the persistence duration to calculate _milestones_. The automated interpretation uses those recorded milestones. An initial threshold crossing can be brief, sustained onset is the first sample in a qualifying sequence and confirmation is the sample at which that sequence meets the persistence requirement.

Failure to meet the establishment criteria does not necessarily indicate that the associated behaviour was absent. Replay of the run-recording in the application can help clarify this.

### Worked Example

_Observation:_ In run 01, group-weighted rotational order first crosses the establishment threshold at 65 s but sustained onset does not occur until 84 s, with establishment confirmed at 86 s while group-weighted polarisation never reaches its establishment threshold.

_Interpretation:_ The first crossing of the group-weighted rotational order threshold did not persist for the required duration. The recorded trajectory between 65 s and 84 s can help distinguish a gradual build-up from repeated interruptions. At the group-weighted level, only rotational order met the establishment criterion. Individual groups may still have exhibited strong alignment.

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/baseline-01-rotational-order.png"
       alt="In baseline run 01, sustained rotational order became established within the settling period and persisted through the remainder of the simulation"
       width="100%">
  <br>
  <em>In baseline run 01, sustained rotational order became established within the settling period and persisted through the remainder of the simulation</em>
</p>

## Behavioural Stability

Based on the _Emergence, aggregation and stability_ section, examine the established spans:

- The number and duration of established spans
- The variability of measurements within each span
- Whether established behaviour is subsequently lost
- Whether behaviour recovers following a confirmed loss
- Whether established behaviour persists until the end of the recording

Long established spans with low variability indicate stability in the measured order, whilst multiple shorter spans with confirmed losses and recoveries indicate more intermittent order. A stable group-weighted value is consistent with individual groups maintaining their order. Follow the order of each group over time to check whether the same groups sustain it.

Distinguish between confirmed loss, termination at the recording boundary and interruption by unavailable measurements as the latter two don't necessarily indicate a loss of behaviour.

If rotation becomes established in an individual group before group-weighted rotational order becomes established, rotation may have developed locally and then become more widespread. Use the recorded group rotation information and replay to check whether more groups, or a larger share of fish, subsequently exhibit rotation. Check for mergers and dissolutions too, since the group-weighted value can rise when weakly rotating groups disappear.

### Worked Example

_Observation:_ Run 03 exhibits two established spans of group-weighted rotational order:

| Established span | Duration | Population SD | Termination    |
| ---------------- | -------- | ------------- | -------------- |
| 14–92.5 s        | 78.5 s   | 0.07836       | Confirmed loss |
| 136.5–300 s      | 163.5 s  | 0.06092       | Recording end  |

_Interpretation:_ Group-weighted rotational order becomes established relatively early and is subsequently lost under the report criteria. After recovery, it remains established for a longer observed period and varies less. This is consistent with more persistent rotation within individual groups during the later span.

_Further investigation:_ Compare individual groups’ rotation across the two spans to check whether the same groups sustain rotation for longer after recovery. Examine the recording and group dynamics around the loss and recovery milestones for changes in which groups contribute to the aggregate.

## Group Dynamics

Refer to the _Group dynamics and candidate episodes_ section, examining the cross-run summary to establish the overall level of group activity and its consistency across runs:

- The number of confirmed structural episodes per minute of recorded simulation time
- Differences in activity rates between runs
- The occurrence of linked reintegrations
- Whether particular runs exhibit substantially greater or lesser group activity

Then examine the individual run details and candidate episodes for evidence of:

- Group fragmentation and subsequent reintegration
- Changes in group membership and structure
- Changes in behavioural order associated with group lifecycle events

Relate these observations to the establishment, loss and recovery of aggregation and behavioural order identified in the preceding sections.

Multiple timeline rows can form one candidate episode, that experiment-level analysis classifies as confirmed, transient or unverified. A linked re-integration connects a confirmed split to a later confirmed merger involving at least two of the resulting groups, with the link following group identities. Replay can show which individual fish moved.

### Worked Example

_Observation:_ In run 01, a confirmed fragmentation and reintegration episode involving groups G3 and G37 is identified between 7 and 10 s:

| Time  | G3 population | G37 population |
| ----- | ------------- | -------------- |
| 6.5 s | 19            | —              |
| 7 s   | 17            | 2              |
| 9 s   | 17            | 2              |
| 9.5 s | 19            | —              |

The episode brings together six related _Event Timeline_ rows.

_Interpretation:_ The linked split and merger are consistent with temporary fragmentation of G3 and subsequent reintegration of G3 and G37.

_Further investigation:_ Replay the suggested interval of 6.5–10.5 s to check which fish moved and examine the circumstances of the split and merger.

## Overall Behavioural Characteristics

Using the _Full run_ and _Post-settling_ sections of the report, consider the following:

- _Polarisation_ — the degree of alignment
- _Rotational order_ — the degree of coordinated rotational movement
- _Mean nearest-neighbour distance_ — the spatial proximity of fish, expressed in body lengths (BL)

Pay particular attention to the following for each metric:

| Statistic                     | What to look for                                                                   |
| ----------------------------- | ---------------------------------------------------------------------------------- |
| Mean                          | The typical level of the measure within a run                                      |
| Minimum and maximum           | The extremes reached during the run                                                |
| Population SD                 | The extent to which the measure fluctuates within the run                          |
| Mean of run means             | The typical mean behaviour across the experiment, with each run given equal weight |
| Range and spread of run means | The extent of the differences between runs                                         |
| Population SD of run means    | The variability in mean behaviour between runs                                     |

The full-run window covers the recorded analysis window while the post-settling window is the subset of samples strictly after the settling threshold. Compare the statistics for those two windows.

- Does collective order increase after the settling threshold?
- Do fish become more or less closely aggregated?
- Does within-run variability increase or decrease?
- Do runs become more or less consistent with one another?

These comparisons show how the summaries change when early samples are omitted. For each measure and window, check which runs contribute and how many of the selected samples contain valid observations.

Note that the settling threshold is an analytical parameter and does not necessarily indicate that stable behaviour has been reached.

### Worked Example

_Observation:_ The cross-run statistics for group-weighted rotational order differ between the full-run and post-settling analysis windows:

| Statistic                  | Full run | Post-settling |
| -------------------------- | -------- | ------------- |
| Mean of run means          | 0.69739  | 0.77705       |
| Spread of run means        | 0.19346  | 0.12101       |
| Population SD of run means | 0.06428  | 0.04160       |

_Interpretation:_ Mean rotational order is higher and run means are less variable in the post-settling window. The trajectories can help show which early changes contributed to the wider spread of full-run means.

However, comparing the post-settling rotational order measures for run 05 reveals the following:

| Measurement basis   | Mean    |
| ------------------- | ------- |
| Group-weighted      | 0.82839 |
| Individual-weighted | 0.82870 |
| Whole population    | 0.09479 |

The two group-based means indicate strong internal rotation. Giving larger groups more weight makes little difference to the post-settling mean in this run. Whole-population rotational order is weak over the same period.

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/baseline-05-group-weighted-rotational-order.png"
       alt="Giving each contributing group equal weight reveals a high degree of internal rotational order"
       width="100%">
  <br>
  <em>Giving each contributing group equal weight reveals a high degree of internal rotational order</em>
</p>

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/baseline-05-rotational-order.png"
       alt="In contrast to the group-based measurements, rotational order measured across the population as a whole is low, illustrating the distinction between internal group organisation and population-wide collective behaviour"
       width="100%">
  <br>
  <em>In contrast to the group-based measurements, rotational order measured across the population as a whole is low, illustrating the distinction between internal group organisation and population-wide collective behaviour</em>
</p>

_Further investigation:_ Examine the spatial structure and recordings to understand why strong internal group rotation does not translate into coherent population-wide rotation.

### Compare Measurement Bases

_Measurement bases_ are the different approaches used to calculate a measure of collective behaviour, determining how individual fish and groups contribute to the resulting value:

- _Group-weighted_ — gives equal weight to each contributing group
- _Individual-weighted_ — weights each contributing group by the number of fish it contains
- _Whole-population_ — calculates the measure directly from all fish taken together

Both group-based measures use groups with a defined reading for the metric and exclude ungrouped fish. The automated interpretation compares the three bases when valid readings are available at the same timestamps in the run and window.

| Observation                                                             | Interpretation                                                        |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------- |
| High group-weighted order and low whole-population order                | Groups move coherently internally while population-wide order is weak |
| Individual-weighted order appreciably greater than group-weighted order | Larger groups may contribute stronger order                           |
| Group-weighted order appreciably greater than individual-weighted order | Smaller groups may contribute stronger order                          |
| Similar order across all three measurement bases                        | Behavioural organisation may be more consistent across the population |

Interpret these differences alongside the spatial aggregation measures, noting that strong internal group organisation does not necessarily imply coherent organisation of the population as a whole.

## Recorded Trajectories

A _recorded trajectory_ is a time series of recorded values for a particular measure over the course of a simulation run, showing how an aspect of spatial organisation or collective behaviour develops and changes over time.

Using the _Recorded trajectories_ section throughout the interpretation, place the summary statistics, milestones and episodes in context with respect to simulation time:

- Recurring patterns of behavioural development across runs
- Gradual or abrupt changes in spatial aggregation or behavioural order
- Sustained periods of relatively stable behaviour
- Fluctuations, interruptions and recoveries
- Relationships between changes in different measures
- Runs that follow substantially different developmental trajectories

Similar run means may conceal markedly different behavioural histories or, conversely, runs that follow different initial trajectories may ultimately develop similar collective behaviour.

### Worked Example

_Observation:_ Runs 01 and 03 exhibit similar full-run mean group-weighted rotational order:

| Run | Mean rotational order |
| --- | --------------------- |
| 01  | 0.68002               |
| 03  | 0.69192               |

However, their behaviour over time differs:

- Run 01 has a sustained onset of rotational order at 84 s, confirmed at 86 s. It then remains established until the recording ends
- Run 03 has a sustained onset at 14 s, confirmed at 16 s. Loss begins at 92.5 s and is confirmed at 94.5 s. Recovery begins at 136.5 s and is confirmed at 138.5 s

_Interpretation:_ Despite exhibiting similar overall mean rotational order, the two runs follow different developmental trajectories. One exhibits relatively late establishment followed by sustained behaviour, whereas the other exhibits early establishment followed by loss and recovery.

_Further investigation:_ Compare the recorded trajectories for these runs alongside their spatial structure trajectories to investigate whether changes in group organisation are associated with these differences in behavioural development.

## Summary

While bringing together the observations, the following questions may help inform the overall interpretation:

- _Emergence:_ Did collective behaviour emerge, and what form did it take?
- _Aggregation:_ How did the population organise itself spatially?
- _Establishment:_ How quickly did collective behaviour become established?
- _Stability:_ How persistent was the established behaviour?
- _Dynamics:_ How did groups and their behaviour evolve over time?
- _Consistency:_ To what extent were the observed behaviours and outcomes consistent across runs?

In particular, it can be useful to distinguish characteristics shared by most or all runs from those observed only in individual runs.

## Automated interpretation

### Overview

_ShoalSim_ includes an option to generate an interpretation report automatically from the JSON file generated by the experiment-level analysis:

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/interpretation-engine.svg"
       alt="Analysis interpretation engine workflow"
       width="100%">
  <br>
  <em>The ShoalSim interpretation engine workflow</em>
</p>

The application checks the structured analysis results for internal consistency and applies deterministic rules using the recorded thresholds, persistence duration and settling threshold. Given the same evidence and rules, the results are reproducible.

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/interpretation-rules-and-synthesis.svg"
       alt="Run evaluation and cross-run synthesis"
       width="100%">
  <br>
  <em>Run evaluation and cross-run synthesis</em>
</p>

The rules check the basis for comparing runs and examine aggregation, behavioural order, stability and group dynamics. The synthesis summarises patterns across the included runs and selects examples for further investigation.

### Environment Preparation

The analysis requires a virtual environment with _ShoalSim_ and the analysis dependencies installed in it. To install the latter, run the following from the root of a working copy of the project:

```bash
python -m pip install '.[analysis]'
```

To enable generation of PDF reports, run the following additional install:

```bash
python -m pip install '.[pdf]'
```

Use that same environment to run the interpretation commands below. `python -m shoalsim.cli` is equivalent to `shoalsim-cli`.

### Running the Interpretation

From the virtual environment prepared above, run the following command:

```sh
shoalsim-cli -e -i -ef /path/to/the/experiment/folder
```

The command reads the existing `experiment-analysis/analysis-results.json` and writes `experiment-analysis/interpretation.html` by default. Add `--pdf` to generate a PDF alongside the HTML.
