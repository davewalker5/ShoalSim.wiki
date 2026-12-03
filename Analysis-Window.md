<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-window.png"
       alt="ShoalSim analysis window displaying polarisation and rotational order over the course of a recorded simulation"
       width="100%">
  <br>
  <em>The ShoalSim analysis window illustrating changes in polarisation and rotational order over the course of a recorded simulation</em>
</p>

_ShoalSim_ provides a separate window for analysing saved run recordings, allowing the development of collective behaviour to be examined over the duration of a simulation. The metrics are calculated for the whole population for each sample, enabling investigation of the emergence, persistence and breakdown of collective organisation, as well as transitions between different behavioural states.

For more information on the available metrics, see the section on [[Behavioural Metrics|Behavioural-Metrics]]. For more information on run recordings, see the section on [[Run Recording|Run-Recording]]

## The Analysis Window

The analysis window is opened using the _Analysis_ option on the main window toolbar. It shows following tabs:

| View                | Description                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------ |
| Time series         | Graphical representation of behavioural measurements over simulation time                        |
| Samples             | Tabular representation of the calculated behavioural measurements at individual recorded samples |
| Replay              | Visual replay of the recorded simulation, synchronised with the time series chart                |
| Summary statistics  | Statistical summary of behavioural measurements across the recorded simulation                   |
| Simulation Settings | The simulation configuration associated with the recording                                       |
| Recording Metadata  | Information describing the recording itself                                                      |

It provides control over the _encounter threshold_, that specifies the distance, expressed in body lengths (BL), below which a pair of individuals is considered to be involved in a close encounter. This parameter controls the sensitivity of the close encounter measurement.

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

The samples show the data that is charted on the _Time Series_ tab of the Analysis window.

## The Replay Tab

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/analysis-replay.png"
       alt="The analysis window 'replay' tab"
       width="100%">
  <br>
  <em>The analysis window 'replay' tab</em>
</p>

The _Replay_ tab allows the user to replay the current run recording, showing the state of the population at each sampling point. As the recording is played, a vertical marker moves along the time series chart to indicate the current position. Similarly, clicking on a point on the chart updates the _Replay_ tab to show the state of the population at that point.

### Summary Statistics Tab

The _Summary Statistics_ tab contains one row per metric, providing:

- Number of valid measurements
- Number of unavailable measurements
- Minimum
- Maximum
- Mean
- Median
- Standard deviation (SD)

These statistics provide a concise quantitative description of the collective behaviour exhibited during the recorded simulation and facilitate comparison between simulation runs.

### Simulation Settings Tab

The _Simulation Settings_ tab contains the simulation settings associated with the recording, including:

- Population size
- Repulsion, orientation and attraction zone radii
- Swimming speed and maximum turning rate
- Field of view and angular noise
- Simulation environment dimensions and boundary conditions
- Initial heading configuration
- Random seed
- Simulation time step

They provide context in which the behaviour developed.

### Recording Metadata Tab

The _Recording Metadata_ tab contains information describing the recording and its analysis, including:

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

The screenshot at the head of this page illustrates changes in polarisation and rotational order over approximately 65 of a simulation run using the "Milling" preset.

Although the simulation parameters are configured to encourage milling behaviour, the resulting collective organisation emerges from the interactions between individuals rather than being explicitly prescribed and several stages of behavioural development can be identified based on the values for rotational order and polarisation:

| Stage                                  | Timing (s) | Description                                                                                               |
| -------------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------- |
| Initial organisation                   | 0–10       | Initial development of rotational organisation without substantial whole-population directional agreement |
| Breakdown of initial organisation      | 10–20      | Both measurements decline, indicating that the initial collective organisation is not sustained           |
| Development of directional agreement   | 20–40      | Polarisation increases substantially as the population develops greater directional agreement             |
| Increasing rotational organisation     | 40–55      | Rotational organisation develops alongside existing directional agreement                                 |
| Emergence of stronger rotational order | 55–65      | Rotational order increases relatively abruptly                                                            |

Rather than developing uniformly towards a state of coherent rotation, the population exhibits fluctuations, transient organisation and changes in the relative strength of directional and rotational order.

The example demonstrates several important characteristics of emergent collective behaviour:

- Behavioural organisation may develop, weaken and subsequently re-emerge
- Different forms of collective organisation may develop concurrently
- Changes in collective organisation may occur relatively abruptly
- Parameters that favour a particular collective behaviour do not necessarily result in its immediate or uninterrupted establishment

## Exporting Analysis Data

The _Export_ button at the top of the Analysis window allows the results of the analysis to be exported to an XLSX workbook. The resulting XLSX file contains four worksheets, corresponding to the tabular data tabs in the Analysis window:

| Worksheet           | Contents                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------- |
| Samples             | Individual metrics calculated at each recorded sample                                       |
| Summary Statistics  | Descriptive statistics calculated for each metric across the recording                      |
| Simulation Settings | The simulation settings associated with the recording                                       |
| Recording Metadata  | Information describing the source recording, sampling characteristics and analysis settings |
