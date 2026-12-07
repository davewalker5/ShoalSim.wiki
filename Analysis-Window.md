<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-window.png"
       alt="ShoalSim analysis window displaying polarisation and rotational order over the course of a recorded simulation"
       width="100%">
  <br>
  <em>The ShoalSim analysis window illustrating changes in polarisation and rotational order over the course of a recorded simulation</em>
</p>

_ShoalSim_ provides a separate window for analysing saved run recordings, allowing the development of collective behaviour to be examined over the duration of a simulation. Whole-population metrics are calculated for every recorded sample, and group metrics are available for the selected sample, enabling investigation of the emergence, persistence and breakdown of collective organisation, as well as transitions between different behavioural states. Group-level measurements allow local organisation to be distinguished from organisation across the population as a whole.

For more information on the available metrics, see the section on [[Behavioural Metrics|Behavioural-Metrics]]. For more information on run recordings, see the section on [[Run Recording|Run-Recording]].

## The Analysis Window

The analysis window is opened using the _Analysis_ option on the main window toolbar. It shows the following tabs:

| View            | Description                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------ |
| Charts          | Graphical representation of behavioural measurements over simulation time                        |
| Samples         | Tabular representation of the calculated behavioural measurements at individual recorded samples |
| Replay          | Visual replay of the recorded simulation, synchronised with the time series chart                |
| Density         | Side-by-side occupancy and mean-density maps for a selected recording interval                   |
| Groups          | Group-based behavioural measurements at the current selected sample                              |
| Population      | Comparison of whole-population and aggregate group measurements at the selected sample           |
| Group Behaviour | Scatter plot comparing group and whole-population behaviour at the selected sample               |
| Summary         | Statistical summary of whole-population measurements across recorded samples                     |
| Settings        | The simulation configuration associated with the recording                                       |
| Metadata        | Information describing the recording itself                                                      |

### Analysis Settings

The _Settings_ button opens the _Analysis Settings_ dialog:

| Section              | Settings                                                                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Population behaviour | _Encounter threshold_ (BL) is the distance below which two fish count as a close encounter                                                               |
| Spatial groups       | _Group distance_ (BL) is the maximum distance at which two fish are directly linked                                                                      |
| Replay               | _Trajectory duration_ is the lookback in simulation seconds for each fish’s trail. It defaults to 2 s                                                    |
| Density maps         | _Grid columns_ and _Grid rows_ set the grid resolution independently. _Start sample_ and _End sample_ select the interval using one-based sample numbers |

Click _Save_ to save the current settings to a JSON analysis preset and _Load_ to restore an existing preset.

If a preset omits `start_sample` or `end_sample`, then on load the values default to the first and last sample in the current recording.

Click _Reset_ to restore the defaults, _OK_ to apply the current values or _Cancel_ to cancel the settings dialog without making any changes.

### Charts Tab

The _Charts_ tab provides a graphical representation of whole-population behavioural measurements over the duration of the recorded simulation. The measurement selector allows the user to choose the measurements to display. Clicking on the chart selects a sample, scrolling zooms the chart, dragging pans the chart and hovering allows individual samples to be inspected. The _Reset View_ button restores the chart view while _Export Chart_ exports the chart to a PNG format file.

### Samples Tab

The _Samples_ tab contains one row per recorded sample, with the following columns:

- Simulation step
- Simulation time (s)
- Polarisation (unitless)
- Rotational order (unitless)
- Mean nearest-neighbour distance (BL)
- Radius of gyration (BL)
- Mean speed (BL/s)
- Close encounters (pairs)

The measurements describe the whole population and supply the whole-population series on the _Charts_ tab.

### The Replay Tab

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-replay.png"
       alt="Analysis window displaying the Replay tab, with dashed boundaries illustrating spatially connected groups of fish"
       width="100%">
  <br>
  <em>Analysis window displaying the Replay tab, with dashed boundaries illustrating spatially connected groups of fish</em>
</p>

The _Replay_ tab allows the user to replay the current run recording, showing the state of the population at each sampling point. As the recording is played, a vertical marker moves along the time series chart to indicate the current position. Similarly, clicking on a point on the chart updates the _Replay_ tab to show the state of the population at that point.

The controls to the left of the viewport toggle the overlays, as follows:

| Option                            | Description                                                                                                                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Show group boundaries             | Displays a dotted outline around each group                                                                                                                         |
| Show group identifiers            | Displays group labels                                                                                                                                               |
| Show group centres and directions | Displays a centre marker, group size (`N`), polarisation (`P`) and a mean heading arrow for each group. Arrow length reflects the level of agreement in the heading |
| Show neighbour connectivity       | Displays lines joining fish that are directly connected to one another                                                                                              |
| Show trajectories                 | Displays lines connecting successive samples for each fish, to display a trajectory                                                                                 |

Use the _Zoom_ slider to magnify the viewport up to 4×, then drag the view to pan as needed.

Clicking _Export View_ saves the current view as a PNG format file.

### Spatial Group Identification

Group membership is determined using the _group distance_ parameter configured in the analysis settings dialog. Group membership is likely to change over the course of the simulation.

If an individual is connected to a second individual, which is itself connected to a third, all three individuals belong to the same group, even if the first and third individuals are separated by more than the configured group distance. Spatial grouping therefore describes the arrangement of individuals and doesn't imply that all the members of a group are engaged in coordinated behaviour.

Group membership respects the boundary conditions of the recording such that in a simulation with periodic boundaries the shortest wrapped distance can link fish across opposite edges. A group contains at least two fish.

### The Density Tab

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-density.png"
       alt="Density tab showing occupancy and mean-density maps side by side with separate colour scales"
       width="100%">
  <br>
  <em>Occupancy and mean density over the full recorded interval</em>
</p>

The _Density_ tab maps where the simulated fish were found over a selected interval onto a grid with both the interval and grid-spacing specified via the analysis settings.

| Chart        | Description                                                                             |
| ------------ | --------------------------------------------------------------------------------------- |
| Occupancy    | The percentage of the interval during which at least one fish occupied a cell           |
| Mean density | The time-weighted average number of fish in a cell divided by its area, in fish per BL² |

Clicking on _Export charts_ saves both maps side by side to a PNG format file.

### The Groups Tab

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-groups.png"
       alt="Analysis window displaying the Groups tab with behavioural measurements for four spatially connected groups"
       width="100%">
  <br>
  <em>Analysis window displaying spatial structure and behavioural measurements for individual groups at the selected sample</em>
</p>

The _Groups_ tab shows the behavioural metrics for each identified group at the selected sample. Centre-based metrics use the group’s own centre, and pairwise metrics consider only fish in that group. _Grouped %_ is the percentage of all fish that belong to groups of at least two. _Mean Group Size_ averages the sizes of those groups.

The group identifiers and colours correspond to those used in the _Replay_ tab at the selected sample, allowing the measured characteristics of a group to be related to its visual representation. Group identifiers are assigned independently at each sample. The same identifier at two samples may refer to different groups.

### The Population Tab

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-population.png"
       alt="Analysis window displaying whole-population measurements alongside group-weighted, individual-weighted and within-group totals"
       width="100%">
  <br>
  <em>Analysis window comparing whole-population measurements with aggregate group measurements at the selected sample</em>
</p>

The _Population_ tab compares whole-population measurements with summaries of group measurements at the selected sample.

| Column              | Calculation                                                                                                                            |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Whole population    | Calculates the metric using all fish, including isolated individuals                                                                   |
| Group-weighted      | Averages the group values, giving each group equal weight so a group of 10 fish contributes as much as a group of 50 fish              |
| Individual-weighted | Averages the group values, weighting each group by its size so a group of 50 fish contributes five times as much as a group of 10 fish |
| Within-group total  | Sums close-encounter pairs whose two members belong to the same group                                                                  |

Both weighted averages include only groups with an available value for the metric and close encounters use the _Within-group total_ column in place of weighted averages. When the encounter threshold exceeds the group distance, the whole-population count can also include pairs from different groups or pairs involving isolated fish.

### The Group Behaviour Tab

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-group-behaviour.png"
       alt="Scatter plot of group and whole-population polarisation and rotational order at the selected sample"
       width="100%">
  <br>
  <em>The Group Behaviour tab comparing individual groups with the whole population at the selected sample</em>
</p>

The _Group Behaviour_ tab compares the behaviour of individual groups with that of the whole population at the selected sample. The horizontal axis shows _polarisation_, which measures how closely fish agree in their heading, and the vertical axis shows _rotational order_, which measures how consistently their headings align with circulation around a centre.

| Marker          | What it represents                                                                                                                                                            |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Coloured circle | A spatially connected group with the colour matching the group in the _Replay_ and _Groups_ tab and the area proportional to the number of fish relative to the largest group |
| Hollow diamond  | The whole population, including isolated fish                                                                                                                                 |

Groups appearing towards the lower right of the chart exhibit strong directional agreement but little rotational order while groups towards the upper left show a pattern consistent with milling.

Clicking on _Export Chart_ saves the current plot as a PNG file.

### Summary Tab

The _Summary_ tab describes the whole-population time series, with one row per metric:

- Number of valid measurements
- Number of unavailable measurements
- Minimum
- Maximum
- Mean
- Median
- Standard deviation (SD)

Each valid recorded sample contributes equally to the statistics. Unavailable values are counted separately and excluded from the calculations. The standard deviation uses the population convention, with the number of valid samples as the divisor.

### Settings Tab

The _Settings_ tab contains the simulation settings associated with the recording, including:

- Population size
- Repulsion, orientation and attraction zone radii
- Swimming speed and maximum turning rate
- Field of view and angular noise
- Simulation environment dimensions and boundary conditions
- Initial heading configuration
- Random seed
- Simulation time step

They provide context in which the behaviour developed.

### Metadata Tab

The _Metadata_ tab contains information describing the recording and its analysis, including:

- Source recording filename
- SHA-256 checksum of the source recording
- Population size and random seed
- Simulation time step
- Recording sample interval, expressed in simulation steps and seconds
- Recorded simulation step and time ranges
- Number of recorded samples
- Model version
- Recording schema version
- Metrics version
- Encounter threshold
- Recording coverage information

The SHA-256 checksum provides a means of verifying the identity and integrity of the source recording independently of its filename.

## Example — Development of Collective Organisation

The screenshot at the top of this page shows the chart of whole-population polarisation and rotational order for the recording of the "Milling" preset. Both measurements fluctuate and remain low across the recording.

Viewed solely at the population level, the measurements suggest relatively little directional or rotational organisation across the population as a whole but the group-level analysis provides a different perspective. At simulation time 50 seconds (sample 101 of 110), the _Replay_ tab shows four spatially connected groups and the _Groups_ tab indicates that all 100 individuals belong to groups, with a mean group size of 25.

The individual group measurements at this sample are shown below:

| Group | Fish | Polarisation | Rotational order |
| ----- | ---: | -----------: | ---------------: |
| G1    |   16 |        0.235 |            0.918 |
| G2    |   32 |        0.218 |            0.816 |
| G3    |   45 |        0.043 |            0.844 |
| G4    |    7 |        0.336 |            0.824 |

All four groups have high rotational order and comparatively low polarisation at this sample, a combination consistent with local milling-like behaviour <sup>[1]</sup>.

The _Population_ tab provides a further comparison of the measurements at the same sample:

| Measurement             | Whole population | Group-weighted | Individual-weighted |
| ----------------------- | ---------------: | -------------: | ------------------: |
| Polarisation            |            0.049 |          0.208 |               0.150 |
| Rotational order        |            0.020 |          0.850 |               0.845 |
| Radius of gyration (BL) |           29.239 |          4.074 |               4.647 |

At 50 s, the whole-population rotational order of 0.020 indicates weak net tangential alignment about the population centre. The group-weighted value of 0.850 shows strong tangential alignment about the groups’ own centres. Establishing how long this pattern persists requires examining successive samples in replay.

## Exporting Analysis Data

To export the analysis data to an XLSX workbook:

- Select the _Export_ option in the analysis window
- A dialog is displayed allowing you to select which datasets should be exported
- Choose at least one dataset to export and click _OK_
- Select the file location and name

The following table summarises the tabs in the exported file:

| Worksheet         | Contents                                                                                                                          | Included when                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Samples           | Whole-population measurements at each recorded sample                                                                             | Whole-population measurements is selected                         |
| Summary           | Descriptive statistics for each whole-population metric across the recording                                                      | Whole-population measurements is selected                         |
| Groups            | One row per identified group at each recorded sample, with its size and behavioural measurements                                  | Individual group measurements is selected                         |
| Spatial Structure | Population size, group and singleton counts, grouped percentage and group sizes at each recorded sample                           | Population structure and aggregate group measurements is selected |
| Population        | Group-weighted and individual-weighted measurements and the total number of within-group close encounters at each recorded sample | Population structure and aggregate group measurements is selected |
| Settings          | Simulation settings associated with the recording                                                                                 | Always                                                            |
| Metadata          | Source recording details, including its checksum, sampling characteristics, analysis thresholds and selected datasets             | Always                                                            |

### Notes

- Group IDs apply only within a given sample, so G1 can refer to different groups at different samples
- The sample index should be used to match rows across worksheets
- A sample with no identified groups has no rows in Groups but will still have records in the _Spatial Structure_ and _Population_ worksheets, when those worksheets are included
- Unavailable measurements appear as blank cells

## References

1. Tunstrøm, K., Katz, Y., Ioannou, C. C., Huepe, C., Lutz, M. J. & Couzin, I. D. (2013). _Collective states, multistability and transitional behavior in schooling fish_. PLOS Computational Biology, 9(2), e1002915. [https://doi.org/10.1371/journal.pcbi.1002915](https://doi.org/10.1371/journal.pcbi.1002915)
