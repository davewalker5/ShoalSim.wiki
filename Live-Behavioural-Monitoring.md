<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/live-monitoring.png"
       alt="ShoalSim displaying 100 simulated fish exhibiting milling behaviour"
       width="100%">
  <br>
  <em>ShoalSim displaying 100 simulated fish using the milling preset, with multiple local aggregations exhibiting apparent milling organisation within a periodic environment</em>
</p>

_ShoalSim_ provides live quantitative measurements of collective behaviour through a series of behavioural metric cards positioned immediately beneath the simulation viewport. These measurements provide an immediate overview of the developing behaviour, relating it to quantitative measures of directional agreement, rotational movement, spatial organisation and individual spacing calculated for the whole population.

Live behavioural monitoring displays the most recent measurements beneath the simulation viewport as the simulation progresses, providing insight into the emergence, persistence and breakdown of collective organisation.

For more information on the available metrics, see the section on [[Behavoural Metrics|Behavioural-Metrics]].

## Example — Milling Preset

The screenshot shows a simulation using the _Milling_ preset, paused at step 1013 (50.650 s). With the default measurement interval of 10 steps, the live cards show the most recent measurements, taken at step 1010 (50.500 s). Each reading describes the whole population at that measurement step.

| Metric                          | Value     |
| ------------------------------- | --------- |
| Polarisation                    | 0.064     |
| Rotational order                | 0.014     |
| Mean nearest-neighbour distance | 1.47 BL   |
| Radius of gyration              | 29.29 BL  |
| Mean speed                      | 3.00 BL/s |
| Close encounters                | 21 pairs  |

The polarisation of 0.064 indicates little overall agreement in the fish’s headings, and the rotational order of 0.014 indicates weak net rotation about the population centre. The viewport nevertheless shows several apparent local mills. A separate group calculation at step 1010, using a 5 BL group distance, found four groups with rotational order ranging from 0.770 to 0.875 about their own centres. This is consistent with local milling at that instant.

The mean nearest-neighbour distance of 1.47 BL describes local spacing, while the radius of gyration of 29.29 BL describes how widely the fish are spread around the population centre. Both measurements account for the arena’s wraparound boundaries. The combination of close neighbours and a widely spread population is consistent with the local aggregations visible in the screenshot.
