<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/live-monitoring.png"
       alt="ShoalSim displaying 100 simulated fish exhibiting milling behaviour"
       width="100%">
  <br>
  <em>ShoalSim displaying 100 simulated fish using the milling preset, with multiple local aggregations exhibiting apparent milling organisation within a periodic environment</em>
</p>

_ShoalSim_ provides live quantitative measurements of collective behaviour through a series of behavioural metric cards positioned immediately beneath the simulation viewport. These measurements provide an immediate overview of the developing behaviour, relating it to quantitative measures of directional agreement, rotational movement, spatial organisation and individual spacing calculated for the whole population.

Live behavioural monitoring displays values for the metrics alongside the chart of the population as the simulation progresses, providing insight into the emergence, persistence and breakdown of collective organisation.

For more information on the available metrics, see the section on [[Behavoural Metrics|Behavioural-Metrics]].

## Example — Milling Preset

The following live metric values are taken from a simulation run using the "Milling" preset, captured at approximately 50 seconds into the simulation:

| Metric                          | Value     |
| ------------------------------- | --------- |
| Polarisation                    | 0.024     |
| Rotational order                | 0.007     |
| Mean nearest-neighbour distance | 1.34 BL   |
| Radius of gyration              | 29.31 BL  |
| Mean speed                      | 3.00 BL/s |
| Close encounters                | 16 pairs  |

The low polarisation value indicates that there is little overall directional agreement across the population and the low rotational order indicates limited coherent rotation about the population centre, although as the screenshot at the head of this page illustrates the population was divided into multiple groups with identifiable rotational organisation within those groups.

The combination of low mean nearest-neighbour distance and relatively high radius of gyration is informative as it indicates that:

- Individuals are generally positioned relatively close to their nearest neighbours
- The population as a whole remains distributed across a larger area

Both are consistent with the emergence of the multiple local aggregations seen in the screenshot.

The example illustrates that a population may exhibit considerable local organisation without exhibiting strong whole-population directional or rotational order.