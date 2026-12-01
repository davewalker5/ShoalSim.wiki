<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/live-monitoring.png"
       alt="ShoalSim displaying 100 simulated fish exhibiting milling behaviour"
       width="100%">
  <br>
  <em>ShoalSim displaying 100 simulated fish using the milling preset, with multiple local aggregations exhibiting apparent milling organisation within a periodic environment</em>
</p>

_ShoalSim_ provides live quantitative measurements of collective behaviour through a series of behavioural metric cards positioned immediately beneath the simulation viewport. These measurements provide an immediate overview of the developing behaviour, relating it to quantitative measures of directional agreement, rotational movement, spatial organisation and individual spacing calculated for the whole population.

## Behavioural Metrics

Six behavioural metrics are displayed beneath the simulation viewport:

| Metric                          | Units | Purpose                                                 |
| ------------------------------- | ----- | ------------------------------------------------------- |
| Polarisation                    | 0–1   | Measures directional agreement                          |
| Rotational order                | 0–1   | Measures coherent rotational movement                   |
| Mean nearest-neighbour distance | BL    | Measures local spacing between individuals              |
| Radius of gyration              | BL    | Measures the spatial spread of the population           |
| Mean speed                      | BL/s  | Describes the average speed of individuals              |
| Close encounters                | Pairs | Measures the number of closely positioned pairs of fish |

Distances are expressed in body lengths (BL), with speeds expressed in body lengths per second (BL/s).

### Polarisation

_Polarisation_ measures the extent to which individual fish are moving in the same direction and is calculated as the magnitude of the mean unit heading vector across the population, with values in the range 0.0 to 1.0:

| Value        | Interpretation                          |
| ------------ | --------------------------------------- |
| Close to 0   | Little overall directional agreement    |
| Intermediate | Partial directional agreement           |
| Close to 1   | Strong directional alignment            |
| 1            | All individuals have identical headings |

High polarisation is characteristic of coordinated directional schooling but low polarisation does not necessarily indicate an absence of collective organisation. For instance:

- A coherently rotating shoal may exhibit very low polarisation because individuals may move in different directions around the group centre
- Multiple internally aligned schools moving in different directions may produce a low whole-population polarisation value

### Rotational Order

Rotational order measures the extent to which fish are moving coherently around the population's spatial centre. For each individual fish, two directions can be established relative to the population centre:

| Direction            | Description                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------------- |
| Radial direction     | The direction extending directly outwards from the population centre through the position of the fish   |
| Tangential direction | The direction perpendicular to the radial direction, representing movement around the population centre |

<img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/rotational-order.svg" alt="Relationship between the radial direction, tangential direction and individual fish heading relative to the population centre" width="100%">

The tangential component of the fish's unit heading vector describes how closely its direction of movement corresponds to movement around the population centre.

Each fish for which a tangential direction can be established contributes a signed value between −1.0 and +1.0.

| Individual movement                      |         Contribution |
| ---------------------------------------- | -------------------: |
| Perfectly tangential, anticlockwise      |                 +1.0 |
| Partially tangential, anticlockwise      | Between 0.0 and +1.0 |
| Directly towards or away from the centre |                  0.0 |
| Partially tangential, clockwise          | Between −1.0 and 0.0 |
| Perfectly tangential, clockwise          |                 −1.0 |

The signed contributions are averaged across the applicable population and the absolute value of the resulting mean is taken to produce the rotational order measurement. Taking the absolute value means that the measurement describes the strength of coherent rotation, irrespective of whether that rotation is clockwise or anticlockwise.

| Rotational order | Interpretation                                                 |
| ---------------- | -------------------------------------------------------------- |
| Close to 0.0     | Little coherent rotation about the population centre           |
| Intermediate     | Partial rotational organisation                                |
| Close to 1.0     | Strong coherent rotational movement                            |
| 1.0              | Perfectly tangential movement in a common rotational direction |

A low rotational order value does not necessarily indicate an absence of rotational movement. If approximately half the population is rotating clockwise and the other half anticlockwise, their signed contributions may cancel one another.

High rotational order combined with low polarisation is characteristic of coherent milling behaviour.

Rotational order depends on the availability of a meaningful population centre. Where such a centre cannot be determined unambiguously, the measurement may be unavailable.

### Mean Nearest-Neighbour Distance and Close Encounters

Mean nearest-neighbour distance, expressed in body lengths (BL), measures the average distance between each individual fish and its closest neighbouring fish and provides an indication of the local spacing of individuals within the population:

- Lower values indicate that individuals are positioned close to their neighbours
- Higher values indicate greater local separation between individuals

This metric describes local spacing rather than the overall extent of the population. For example, several compact but widely separated groups of fish may produce a low mean nearest-neighbour distance despite the population as a whole occupying a large area.

The related close encounters metric measures the number of distinct pairs of fish whose separation is below a defined distance threshold.

### Radius of Gyration

Radius of gyration measures the overall spatial spread of the population around its centre. For each individual fish, the distance between its position and the population centre is calculated before calculating the characteristic radius describing the spatial extent of the population using their _root mean square (RMS)_.

<p align="center">
    <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/radius-of-gyration.svg" alt="Individual fish distances from the population centre and the resulting radius of gyration" width="100%">
  <br>
  <em>Relationship between individual distances from the population centre and the radius of gyration</em>
</p>

The calculation involves four steps:

1. Calculate the distance of each fish from the population centre
2. Square each of these distances
3. Calculate the arithmetic mean of the squared distances
4. Take the square root of the resulting mean

Squaring the distances gives greater influence to individuals located further from the population centre and taking the square root returns the measurement to its original units of distance, in this case body lengths (BL). It should be noted that the resulting radius does _not_ define a boundary enclosing the whole population and some individuals may be located outside it.

As a general rule, a lower radius of gyration indicates a more spatially concentrated population while higher values indicate a more dispersed population.

Radius of gyration differs from mean nearest-neighbour distance as its focus is the spatial organisation of the population as a whole rather than the local spacing of individuals. A large, coherent milling formation may have a relatively high radius of gyration despite exhibiting strong collective organisation while a population of several compact but widely separated groups may exhibit a high radius of gyration combined with a low mean nearest-neighbour distance.

As with rotational order, radius of gyration requires a population centre and will be unavailable where such a centre can't be determined.

### Mean Speed

Mean speed measures the mean fish speed across the population, expressed in body lengths per second (BL/s).

In the current model, all individuals move at a common configured speed so the metric reflects the value specified in the simulation settings rather than an emergent property of collective behaviour.

## Interpreting the Metrics

The following table illustrates some combinations of metrics that may be associated with recognisable collective behaviours:

| Behaviour             | Polarisation                       | Rotational order        | Spatial characteristics                                       |
| --------------------- | ---------------------------------- | ----------------------- | ------------------------------------------------------------- |
| Dispersed population  | Generally low with random headings | Low or unavailable      | Greater individual separation and spatial spread              |
| Disordered shoaling   | Low                                | Low                     | Individuals aggregate without strong directional coordination |
| Coordinated schooling | High                               | Generally low           | Individuals aggregate and move in a common direction          |
| Coherent milling      | Low                                | High                    | Individuals rotate around a common centre                     |
| Fragmented population | Variable                           | Variable or unavailable | Multiple spatially separated groups                           |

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