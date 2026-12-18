_ShoalSim_ calculates six behavioural metrics describing the movement, spatial organisation and collective behaviour of simulated fish at a given time step. Comparing successive samples helps examine the emergence, persistence and breakdown of collective organisation and transitions between behavioural states.

The metrics are used in two contexts:

| Context                     | Description                                                                                                       |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Live behavioural monitoring | Providing an indication of the current behavioural characteristics of the population as the simulation progresses |
| Recorded run analysis       | Retrospective examination of how behavioural characteristics change over the course of a recorded simulation      |

The behavioural metrics are:

| Metric                          | Units          | Purpose                                                 |
| ------------------------------- | -------------- | ------------------------------------------------------- |
| Polarisation                    | Unitless (0–1) | Measures directional agreement                          |
| Rotational order                | Unitless (0–1) | Measures net tangential alignment                       |
| Mean nearest-neighbour distance | BL             | Measures local spacing between individuals              |
| Radius of gyration              | BL             | Measures the spatial spread of the population           |
| Mean speed                      | BL/s           | Describes the average speed of individuals              |
| Close encounters                | Pairs          | Measures the number of closely positioned pairs of fish |

Distances are expressed in body lengths (BL), with speeds expressed in body lengths per second (BL/s).

Distance-based metrics respect the simulation boundaries. When using enclosed boundaries, pair distances are ordinary straight-line distances and the centre is the arithmetic mean of fish positions while. If periodic boundaries are selected, pair distances use the shortest separation across the wraparound edges.

If there is no unique periodic centre, rotational order and radius of gyration are unavailable.

Group measurements apply these same conventions to each group's members.

## Scientific Provenance

Couzin et al. used polarisation and angular momentum about the group centre to distinguish swarming, milling and coordinated directional movement in a simulation. In their angular momentum equation, each fish's contribution depends on its distance from the centre as well as its heading. For two fish with the same tangential alignment, a fish twice as far from the centre contributes twice as much. <sup>[1]</sup>

Tunstrøm et al. tracked golden shiners in a tank and used polarisation and rotational order to examine transitions between collective states. Their rotational order calculation scales the vector from the centre to each fish to unit length so fish with the same tangential alignment contribute equally wherever a tangent can be defined. They calculated both measures for each step and smoothed the resulting time series with a one-second moving average. <sup>[2]</sup>

_ShoalSim_ uses simulated headings to measure polarisation and follows Tunstrøm et al.'s unit-vector formulation for rotational order. The Analysis window reports scores at individual recorded samples while the Summary tab averages the available whole-population scores across the recording and the Groups tab applies the measures to each spatially connected group at the selected sample. <sup>[2]</sup>

Lopez et al. reviewed how observations of fish movement inform schooling models, including models that use fixed or variable swimming speeds. Xue et al. tracked rummy-nose tetras under different light levels and compared experimental measurements with model simulations. Their measurements included swimming speed and nearest-neighbour distance. _ShoalSim_ uses mean nearest-neighbour distance to describe local spacing at each sample. Mean speed equals the configured swimming speed in constant-speed runs and reflects changes in individual swimming speeds during predator escape and subsequent recovery. <sup>[3],[4]</sup>

The application uses radius of gyration to describe how far the fish are spread around their centre. The standard definition weights each squared distance by mass, giving heavier objects more influence. _ShoalSim_ gives every fish equal weight, then takes the square root of the average squared distance. <sup>[5]</sup>

_Close encounters_ is a _ShoalSim_ metric. At each sample it counts distinct pairs of fish whose separation is below a configurable threshold. A pair that stays close across several samples can contribute to the count at each one.

It should also be noted that group membership arises from the choice of analytical parameters so the resulting measurements characterise emergent collective organisation under a specified analytical parameter set, rather than establishing an objectively unique partitioning of the population or a biologically validated definition of a shoal.

## Simulation Timesteps and Recorded Samples

A distinction should be made between a simulation timestep, during which the model updates the state of the simulated population, and a recorded sample, which represents an observation of that population at a particular point in simulated time:

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/simulation-timesteps-and-recorded-samples.svg" alt="Two aligned timelines showing simulation updates every 0.05 seconds and recorded samples every 0.25 seconds, illustrating how a transient event can occur between recorded observations" width="100%">
  <br>
  <em>The distinction between simulation timesteps and recorded samples. In this illustrative example, the model updates every 0.05 seconds but observations are recorded every 0.25 seconds. Short-lived behavioural or structural events occurring between recorded samples may not be directly captured in the recording</em>
</p>

The analytical measurements described in this chapter are calculated from recorded samples. Comparing successive samples allows changes in collective organisation to be investigated. It should be noted that the resolution of the recording has an impact on the ability of the analysis to detect short-lived behavioural and structural changes.

## Polarisation

_Polarisation_ measures directional agreement at a single sample. It is the magnitude of the mean unit heading vector across the population or group, with values in the range 0.0 to 1.0.

The _Summary_ tab in the [[Analysis Window|Analysis-Window]] averages the whole-population polarisation scores across all recorded samples. Each score is calculated before averaging across samples, so a school that stays aligned while changing direction can still have a high mean polarisation.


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

Rotational order measures how consistently fish headings align with circulation about the population or group centre at a single sample. For each fish away from the centre, two directions can be established:

| Direction            | Description                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------------- |
| Radial direction     | The direction extending directly outwards from the population centre through the position of the fish   |
| Tangential direction | The direction perpendicular to the radial direction, representing movement around the population centre |

<img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/rotational-order.svg" alt="Relationship between the radial direction, tangential direction and individual fish heading relative to the population centre" width="100%">

The tangential component of the fish's unit heading vector measures how closely its heading aligns with the tangent about the centre.

Each fish for which a tangential direction can be established contributes a signed value between −1.0 and +1.0.

| Individual fish heading                  | Signed contribution from one fish |
| ---------------------------------------- | --------------------------------: |
| Perfectly tangential, anticlockwise      |                              +1.0 |
| Partially tangential, anticlockwise      |              Between 0.0 and +1.0 |
| Directly towards or away from the centre |                               0.0 |
| Partially tangential, clockwise          |              Between −1.0 and 0.0 |
| Perfectly tangential, clockwise          |                              −1.0 |

The signed contributions are averaged over all fish in the measured population or group. Fish at or numerically indistinguishable from the centre contribute zero and are included in the denominator. ShoalSim takes the absolute value only after averaging the signed contributions. This produces the rotational order score for the population or group at that sample, on a scale from 0 to 1.

| Rotational order | Interpretation                                                                 |
| ---------------- | ------------------------------------------------------------------------------ |
| Close to 0.0     | Weak net tangential alignment about the centre                                 |
| Intermediate     | Partial rotational organisation                                                |
| Close to 1.0     | Strong tangential alignment in a common rotational direction                   |
| 1.0              | Every fish has a perfectly tangential heading in the same rotational direction |

A low value for rotational order does not necessarily indicate an absence of rotational movement. If approximately half the population is rotating clockwise and the other half anticlockwise, their signed contributions may cancel one another.

High rotational order combined with low polarisation is _consistent_ with milling <sup>[2]</sup> but successive samples should be examined to establish whether the fish actually circulate and, if so, whether the pattern persists.

Rotational order is unavailable if the centre is ambiguous or if every fish is at or numerically indistinguishable from the centre. For coincident fish, rotational order is unavailable and the radius of gyration is zero.

The _Summary_ tab in the [[Analysis Window|Analysis-Window]] averages the whole-population rotational order scores across all recorded samples where rotational order is available. Within a sample, _ShoalSim_ averages the signed contributions before taking the absolute value, so two fish contributing +1 and −1 give a sample score of 0. If two separate samples have signed averages of +1 and −1, each sample score is 1 and their Summary mean is 1.

## Mean Nearest-Neighbour Distance and Close Encounters

Mean nearest-neighbour distance, expressed in body lengths (BL), measures the average distance between each individual fish and its closest neighbouring fish and provides an indication of the local spacing of individuals within the population:

- Lower values indicate that individuals are positioned close to their neighbours
- Higher values indicate greater local separation between individuals

This metric describes local spacing rather than the overall extent of the population. For example, several compact but widely separated groups of fish may produce a low mean nearest-neighbour distance despite the population as a whole occupying a large area.

The related close encounters metric counts distinct pairs of fish whose separation is strictly below the configured threshold at the sample.

## Radius of Gyration

Radius of gyration measures the spatial spread of a population or group around its own centre. Each fish contributes equally to the _root mean square (RMS)_ of the distances to that centre <sup>[5]</sup>.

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

Mean speed is the average swimming speed of all fish at a given point in the simulation, expressed in body lengths per second (BL/s). It equals the configured swimming speed in constant-speed runs and reflects changes in individual swimming speeds during predator escape and subsequent recovery.

## Interpreting the Metrics

The table illustrates how combinations of measurements can support interpretations of collective behaviour. Spatial context from the "Replay" function (see [[Analysis Window|Analysis-Window]] for details) and examination of successive samples help distinguish bettween different behaviours that produce similar readings at a given instant:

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
5. International Union of Pure and Applied Chemistry (IUPAC). _Radius of gyration._ Compendium of Chemical Terminology (the Gold Book). [https://doi.org/10.1351/goldbook.R05121](https://doi.org/10.1351/goldbook.R05121)
