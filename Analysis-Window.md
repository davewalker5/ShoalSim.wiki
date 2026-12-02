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
| Summary statistics  | Statistical summary of behavioural measurements across the recorded simulation                   |
| Simulation Settings | The simulation configuration associated with the recording                                       |
| Recording Metadata  | Information describing the recording itself                                                      |

It provides control over the _encounter threshold_, that specifies the distance, expressed in body lengths (BL), below which a pair of individuals is considered to be involved in a close encounter. This parameter controls the sensitivity of the close encounter measurement.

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
