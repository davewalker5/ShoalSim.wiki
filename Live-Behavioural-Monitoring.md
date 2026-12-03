_ShoalSim_ calculates six behavioural metrics that provide quantitative descriptions of the movement, spatial organisation and collective behaviour of the simulated fish population as a whole, calculated at a given time step.

Individual measurements describe the behavioural of the population at a particular step and examining how they change over time provides insights into the emergence, persistence and breakdown of collective behaviours, as well as transitions between different states.

The metrics are used in two contexts:

| Context                     | Description                                                                                                       |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Live behavioural monitoring | Providing an indication of the current behavioural characteristics of the population as the simulation progresses |
| Recorded run analysis       | Retrospective examination of how behavioural characteristics change over the course of a recorded simulation      |

The behavioural metrics are:

| Metric                          | Units | Purpose                                                 |
| ------------------------------- | ----- | ------------------------------------------------------- |
| Polarisation                    | 0–1   | Measures directional agreement                          |
| Rotational order                | 0–1   | Measures coherent rotational movement                   |
| Mean nearest-neighbour distance | BL    | Measures local spacing between individuals              |
| Radius of gyration              | BL    | Measures the spatial spread of the population           |
| Mean speed                      | BL/s  | Describes the average speed of individuals              |
| Close encounters                | Pairs | Measures the number of closely positioned pairs of fish |

Distances are expressed in body lengths (BL), with speeds expressed in body lengths per second (BL/s).

## Scientific Provenance

The implemented metrics are grounded in established approaches to the quantitative analysis of collective animal behaviour:

1. _Polarisation_ and _rotational order_ correspond to the collective order parameters used by Couzin et al. <sup>[1]</sup> to characterise emergent behavioural states, including swarming, milling and coordinated directional movement
2. Their applicability to real fish schools has subsequently been demonstrated through empirical research <sup>[2]</sup>
3. _Mean nearest-neighbour distance_ and _radius of gyration_ are established measures of local spatial organisation and overall group dispersion respectively, whilst mean speed provides a conventional kinematic measure of individual movement at the population level <sup>[3, 4]</sup>
4. The _close encounters_ metric is an application-specific measure of proximity between individuals, based on a configurable separation threshold, rather than a direct measure of physical collisions or distinct encounter events

Together, the metrics provide a scientifically grounded framework for investigating the directional, rotational, spatial and movement characteristics of simulated fish populations.

## Polarisation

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

## Rotational Order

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

## Mean Nearest-Neighbour Distance and Close Encounters

Mean nearest-neighbour distance, expressed in body lengths (BL), measures the average distance between each individual fish and its closest neighbouring fish and provides an indication of the local spacing of individuals within the population:

- Lower values indicate that individuals are positioned close to their neighbours
- Higher values indicate greater local separation between individuals

This metric describes local spacing rather than the overall extent of the population. For example, several compact but widely separated groups of fish may produce a low mean nearest-neighbour distance despite the population as a whole occupying a large area.

The related close encounters metric measures the number of distinct pairs of fish whose separation is below a defined distance threshold.

## Radius of Gyration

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

## Mean Speed

Mean speed measures the mean fish speed across the population, expressed in body lengths per second (BL/s).

In the current model, all individuals move at a common configured speed so the metric reflects the value specified in the simulation settings rather than an emergent property of collective behaviour.

## Interpreting the Metrics

The metrics are complementary and should be considered in combination rather than isolation. The following table illustrates some combinations of metrics that may be associated with recognisable collective behaviours:

| Behaviour             | Polarisation                       | Rotational order        | Spatial characteristics                                       |
| --------------------- | ---------------------------------- | ----------------------- | ------------------------------------------------------------- |
| Dispersed population  | Generally low with random headings | Low or unavailable      | Greater individual separation and spatial spread              |
| Disordered shoaling   | Low                                | Low                     | Individuals aggregate without strong directional coordination |
| Coordinated schooling | High                               | Generally low           | Individuals aggregate and move in a common direction          |
| Coherent milling      | Low                                | High                    | Individuals rotate around a common centre                     |
| Fragmented population | Variable                           | Variable or unavailable | Multiple spatially separated groups                           |

## References

1. Couzin, I. D., Krause, J., James, R., Ruxton, G. D. & Franks, N. R. (2002). _Collective memory and spatial sorting in animal groups._ Journal of Theoretical Biology, 218(1), 1–11. [https://doi.org/10.1006/jtbi.2002.3065](https://doi.org/10.1006/jtbi.2002.3065)
2. Tunstrøm, K., Katz, Y., Ioannou, C. C., Huepe, C., Lutz, M. J. & Couzin, I. D. (2013). _Collective states, multistability and transitional behavior in schooling fish._ PLOS Computational Biology, 9(2), e1002915. [https://doi.org/10.1371/journal.pcbi.1002915](https://doi.org/10.1371/journal.pcbi.1002915)
3. Lopez, U., Gautrais, J., Couzin, I. D. & Theraulaz, G. (2012). _From behavioural analyses to models of collective motion in fish schools._ Interface Focus, 2(6), 693–707. [https://doi.org/10.1098/rsfs.2012.0033](https://doi.org/10.1098/rsfs.2012.0033)
4. Xue, T., Li, X., Lin, G., Escobedo, R., Han, Z., Chen, X. et al. (2023). _Tuning social interactions' strength drives collective response to light intensity in schooling fish._ PLOS Computational Biology, 19(11), e1011636. [https://doi.org/10.1371/journal.pcbi.1011636](https://doi.org/10.1371/journal.pcbi.1011636)
