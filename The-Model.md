## Introduction

_ShoalSim_ uses an agent-based simulation to explore the emergence of collective behaviour in fish shoals and schools. Rather than prescribing the behaviour of a shoal as a whole, it models the behaviour of individual fish with each one responding to its neighbours according to a relatively small set of behavioural rules. As a result, collective organisation emerges from the interactions between individuals.

This approach allows the investigation of a fundamental question in collective animal behaviour:

> How can complex, coordinated group behaviour emerge from relatively simple behavioural rules operating at the level of individual animals?

The model implemented in ShoalSim is a two-dimensional adaptation of the three-zone model of collective animal behaviour described by Couzin et al. (2002) [1].

The parameter defaults are illustrative and have not been calibrated against any particular fish species.

## Scientific Background

The computational modelling of collective animal behaviour has a long history. Aoki (1982) <sup>[2]</sup> developed an early simulation of fish schooling based on interactions between neighbouring individuals, demonstrating how individual behavioural responses could contribute to the formation and maintenance of schools. Reynolds (1987) <sup>[3]</sup> subsequently introduced the influential *Boids* model, which simulated collective movement using three principal behavioural mechanisms:

| Mechanism   | Description                                              |
| ----------- | -------------------------------------------------------- |
| Repulsion   | Avoiding excessive proximity to neighbouring individuals |
| Orientation | Adjusting direction to match neighbouring individuals    |
| Attraction  | Moving towards neighbouring individuals                  |

Although originally developed in the context of computer graphics and animation, the approach illustrated how apparently complex collective movement could arise without centralised control.

Couzin et al. (2002) <sup>[1]</sup> developed a biologically motivated model in which individual animals respond differently to neighbours depending on their distance and relative position. Their model demonstrated the emergence of several forms of collective organisation, including disordered aggregation, rotational movement and highly polarised collective motion and considered a three-dimensional environment.

_ShoalSim_ builds upon these principles, adapting them for a _two-dimensional_ simulation environment and making a set of explicit implementation decisions concerning:

- Homogeneous populations
- Zone boundary inclusion
- Normalisation and combination of behavioural resultants
- Gaussian angular noise and timestep scaling
- Turning-rate constraints
- Periodic and reflecting boundary conditions
- Initialisation and reproducibility

These decisions define the behaviour of the _ShoalSim_ implementation and should be considered when interpreting simulation results or comparing them with published research.

## Model Assumptions

The current simulation uses a homogeneous population of fish moving within a rectangular two-dimensional environment. The baseline schooling model makes the following assumptions:

- All fish share the same behavioural parameters
- All fish move at the same configured speed
- Individuals respond to neighbouring fish through local behavioural rules
- Perception may be restricted by a configurable field of view
- Changes in heading are constrained by a maximum steering rate
- Individual movement incorporates stochastic variation
- Behavioural interactions are evaluated at discrete intervals of simulated time
- There is no designated leader or central mechanism controlling collective movement

The model represents fish as _behavioural agents_ rather than detailed physical or physiological representations of animals and does not explicitly model hydrodynamics, energy expenditure, sensory processing, anatomy or species-specific behaviour. The optional [[Predator Avoidance|Predator-Avoidance]] rules allow individual swimming speeds to change during escape and recovery.

## Coordinate System and Units

The simulation operates in a two-dimensional Cartesian coordinate system with the origin at the bottom left. Internally, headings are represented in radians and measured anticlockwise from the positive x-axis.

| Heading | Direction |
| ------- | --------- |
| 0°      | Right     |
| 90°     | Up        |
| 180°    | Left      |
| 270°    | Down      |

### Body Lengths

Spatial quantities are expressed in relative body lengths (_BL_), rather than absolute physical units such as metres, with 1 BL representing the nominal length of an individual. This approach allows the model to be investigated without assuming a particular physical size or species.

| Quantity                 | Unit       |
| ------------------------ | ---------- |
| Position                 | BL         |
| Environmental dimensions | BL         |
| Behavioural zone radii   | BL         |
| Movement speed           | BL/s       |
| Maximum turning rate     | Degrees/s  |
| Field of view            | Degrees    |
| Angular noise            | Degrees/√s |
| Simulation time          | Seconds    |
| Simulation timestep      | Seconds    |

## Initial Conditions

### Positions

At the start of a simulation, each fish is placed randomly within the environment, with all locations equally likely and no initial shoal structure is imposed. This helps to ensure that any subsequent spatial organisation arises from the operation of the behavioural model, rather than from a deliberately constructed initial formation.

### Headings

_ShoalSim_ supports two initial heading configurations:

| Configuration    | Description                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Random Headings  | Each fish is assigned a random heading, with all directions equally likely, independently of the headings of other fish |
| Aligned Headings | All fish initially face along the positive x-axis                                                                       |

Comparing simulations with random and aligned initial headings provides a means of investigating the influence of initial conditions on collective organisation.

## Behavioural Zones

<img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/behavioural-zones.svg" alt="The three behavioural zones surrounding an individual fish" width="100%">

The principal behavioural mechanism in _ShoalSim_ is the three-zone interaction model in which each fish is notionally surrounded by three concentric behavioural regions representing responses to neighbouring fish at different distances:

| Zone                      | Behavioural Response                                  |
| ------------------------- | ----------------------------------------------------- |
| Zone of repulsion (ZOR)   | Move away from nearby individuals                    |
| Zone of orientation (ZOO) | Align with the direction of neighbouring individuals |
| Zone of attraction (ZOA)  | Move towards neighbouring individuals                |

The zone radii define the outer boundaries of the three zones, rather than their individual widths, and must be ordered such that:

```text
Repulsion Radius <= Orientation Radius <= Attraction Radius
```

Equal adjacent radii produce an empty zone so, for example, setting both the repulsion and orientation radii to 1 BL disables orientation while setting the repulsion radius to 0 disables repulsion.

The outer boundary of each zone is inclusive and the preceding zone's outer boundary is excluded such that a neighbouring fish belongs to a maximum of one behavioural zone.

### Zone of Repulsion

The zone of repulsion represents the tendency of individuals to avoid close proximity to neighbouring fish.

For each neighbour within this zone, a unit vector pointing away from that neighbour is calculated and these vectors are summed to produce the repulsion response. Since each contribution to the result is a unit vector, the response depends only on the directions and distribution of nearby neighbours, _not_ on their distances. Repulsion takes precedence over attraction and orientation so when there are neighbours in the zone of repulsion the latter two responses are ignored and as repulsion is independent of field of view neighbours behind a fish can contribute to its repulsion response.

Where neighbours are located in opposing directions, their repulsion vectors may partially or completely cancel and, if the resultant is close to zero, the fish retains its current heading rather than responding to orientation or attraction.

The mechanism encourages separation but does not impose a rigid minimum separation distance or guarantee collision-free movement.

### Zone of Orientation

<img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/orientation-steering.svg" alt="Neighbour headings in the orientation zone are summed to produce an orientation resultant. That direction becomes the desired heading" width="100%">

Orientation encourages directional alignment and contributes to the emergence of coordinated schooling behaviour.

The zone of orientation represents the tendency of fish to align their movement with that of neighbouring individuals. Unit vectors representing the headings of perceptible neighbours in this zone are calculated and summed to produce an orientation resultant that represents the collective direction of movement of those neighbours. If that resultant is non-negligible, it is normalised to unit length and used to represent the direction in which the fish would need to travel to align with its neighbours.

In the absence of repulsion and attraction responses, this direction becomes the desired heading of the fish, that turns towards it, subject to the maximum turning rate. The fish therefore aligns progressively over successive simulation steps.

### Zone of Attraction

<img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/attraction-steering.svg" alt="Unit vectors pointing towards neighbouring fish are summed to produce an attraction resultant. In the absence of repulsion and orientation responses, its direction becomes the desired heading of the fish" width="100%">

The zone of attraction represents the tendency of fish to associate with other individuals and encourages the formation and maintenance of spatial aggregations and contributes to the cohesion of a shoal. Without it, individuals may disperse or fail to maintain cohesive groups.

Orientation encourages a fish to align its direction of movement with that of its neighbours while attraction encourages it to move towards them. Orientation is therefore concerned with the _headings_ of neighbouring individuals, irrespective of their relative positions within the orientation zone, whilst attraction is concerned with their _positions_, irrespective of their headings.

For each perceptible neighbour within this zone, a unit vector pointing from the fish towards that neighbour is calculated and the results are summed to produce an attraction resultant, representing the collective direction towards neighbouring individuals. Where neighbours are concentrated in a particular direction, their individual vectors reinforce one another and where they are distributed in opposing directions, their vectors may partially or completely cancel.

In the absence of repulsion and orientation responses, this direction becomes the desired heading of the fish and the fish then turns towards it, subject to the maximum turning rate.

### Combining Behavioural Responses

As stated above, repulsion takes precedence over both orientation and attraction, but in the absence of neighbours within the repulsion zone a fish may respond to neighbours in the other zones. The orientation and attraction resultants are calculated independently and normalised to unit length before being added together, giving the two behavioural mechanisms equal weight, irrespective of the number of neighbours contributing to each resultant:

$$
\mathbf{F}_{\text{school}} =
\begin{cases}
\mathbf{R} & \text{if repulsion is required}\\
\hat{\mathbf{A}}+\hat{\mathbf{C}} & \text{otherwise}
\end{cases}
$$

The direction of the combined resultant becomes the desired heading of the fish or, if the resultant is sufficiently close to zero, the fish retains its current heading.

Random angular variation and the maximum turning-rate constraint are subsequently applied.

## Field of View

<img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/field-of-view.svg" alt="A 270° field of view with a 90° rear blind region. Repulsion operates in all directions, whilst orientation and attraction are restricted to the field of view" width="100%">

Real fish do not necessarily perceive or respond equally to individuals in every direction and _ShoalSim_ represents directional perception using a configurable field of view. The field of view is centred symmetrically around the current heading of the fish:

For example:

| Field of view | Perceptible region                 |
| ------------- | ---------------------------------- |
| 90°           | 45° on either side of the heading  |
| 180°          | 90° on either side of the heading  |
| 270°          | 135° on either side of the heading |
| 360°          | All directions                     |

The field-of-view is applied to orientation and attraction but not to repulsion and reducing the field of view allows investigation of how restricted perception influences group cohesion, directional agreement and the propagation of behavioural changes through a population. It should be noted, though, that this is an abstract representation of perception rather than a detailed model of fish vision or lateral-line sensory mechanisms.

## Random Angular Variation

Perfectly deterministic behavioural rules would not capture the variability inherent in the movement of living animals so _ShoalSim_ introduces a small amount of random angular variation, stochastic angular noise, into the desired heading of each fish. At each simulation step, an independent random adjustment is calculated for each fish and applied to its desired heading.

These adjustments follow a normal, or Gaussian, distribution centred on zero, meaning that small changes in direction are more likely than large ones, and the standard deviation, which describes the spread of these random adjustments, is calculated as:

```
σ = noise × √dt
```

Where:

- σ is the standard deviation of the random angular adjustment, in degrees.
- noise is the configured angular noise parameter, in degrees per square root second.
- dt is the duration of a simulation step, in seconds.

Clockwise and anticlockwise adjustments are equally likely and increasing the noise parameter increases the variability of individual behaviour while setting it to zero removes random angular adjustments entirely.

The use of the square root of the timestep accounts for how frequently random angular adjustments are made. A shorter timestep means that more adjustments are made during each second of simulated time so, if the size of the adjustments remained unchanged, reducing the timestep would increase the overall influence of random noise on the behaviour of the fish. Scaling the noise by the square root of the timestep compensates for this.

Shorter timesteps therefore produce smaller but more frequent random adjustments, whilst longer timesteps produce larger but less frequent adjustments.

This scaling applies to the random adjustments themselves. Other factors, including the maximum turning rate and interactions between individuals, mean that changing the timestep may still affect the overall behaviour of the simulation.

## Movement

At each simulation step, the behavioural rules described above determine the desired heading of each fish but real fish cannot change their direction of movement instantaneously and _ShoalSim_ represents this physical constraint through a maximum turning rate, expressed in degrees per second. The maximum angle through which a fish can turn during a single simulation step is calculated as:

```
Maximum angular displacement = maximum turning rate × dt
```

For example, a maximum turning rate of 90°/s and a timestep of 0.05 seconds allows a fish to turn through a maximum of 4.5° during each simulation step.

Once its new heading has been calculated, the fish moves at the swimming speed chosen for that step, expressed in body lengths per second (BL/s). The distance travelled during each simulation step is calculated as:

```
Distance = speed × dt
```

For example, at a speed of 2 BL/s and a timestep of 0.05 seconds, a fish travels 0.1 BL during each simulation step.

## Environment and Environmental Boundaries

<img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/boundary-conditions.svg" alt="Comparison of periodic and enclosed boundary conditions. Periodic boundaries preserve the heading of an individual, whilst enclosed boundaries reflect its direction of movement at the wall" width="100%">

The fish move within a rectangular environment the dimensions of which, along with the number of fish, determine population density. The environment supports two types of boundary.

_Periodic boundary conditions_ (PBCs) are a well-established technique used in computational modelling to reduce the influence of environmental boundaries <sup>[6]</sup>. In _ShoalSim_, they allow fish leaving one side of the environment to re-enter through the opposite side without changing their speed or direction of movement. 

In contrast, _enclosed boundaries_ act as reflecting walls. When a fish encounters a wall, the component of its movement perpendicular to the wall is reversed, whilst the component parallel to the wall remains unchanged. The fish therefore changes direction without changing its speed. Boundary reflections are treated separately from behavioural steering and are not subject to the maximum turning-rate constraint.

_Periodic boundaries_ also affect perception of neighbours, with the model using the shortest route between two fish, including routes that cross boundaries, a technique known as the _minimum-image convention_ <sup>[6]</sup>.

Consequently, two fish appearing close to opposite edges of the graphical display may actually be close neighbours within the simulated environment.

Similarly, a shoal may appear to be divided into separate groups at opposite edges of the display, whilst remaining a single cohesive group within the model.

## Simulation Update Sequence

Without predator avoidance, each simulation step follows the sequence described below:

1. Determine relative separations between individuals, accounting for the configured boundary model
2. Identify neighbouring individuals within each behavioural zone
3. Apply field-of-view restrictions to orientation and attraction
4. Calculate the appropriate behavioural response, giving priority to repulsion
5. Determine the desired heading
6. Apply independent angular noise
7. Constrain the heading change using the maximum turning rate
8. Move each individual at the configured movement speed using its new heading
9. Apply the environmental boundary conditions
10. Advance the simulation clock

All behavioural calculations use the positions and headings of individuals from the previous simulation step. The new positions and headings are calculated without allowing changes to one fish to influence the calculations for another fish during the same step.

This ensures that the behavioural responses do not depend on the order in which individual fish are processed.

## Emergent Collective Behaviour

An important characteristic of the model is that collective behavioural patterns are not explicitly prescribed, with no rules instructing the population to form a single shoal, swim in a circle or travel collectively in a particular direction.

Instead, collective organisation emerges from the repeated application of individual behavioural rules and Couzin et al. (2002) <sup>[1]</sup> demonstrated how changes in individual interaction rules can produce substantially different forms of collective organisation.

Potential forms of collective behaviour include:

| Behaviour               | Description                                                                  |
| ----------------------- | ---------------------------------------------------------------------------- |
| Dispersed population    | Individuals remain relatively isolated or form only transient associations  |
| Disordered shoaling     | Individuals aggregate without a consistent collective direction of movement |
| Polarised schooling     | Individuals move in a broadly consistent direction                          |
| Milling                 | Individuals exhibit coordinated rotational movement                        |
| Fragmentation           | The population separates into multiple spatially distinct groups            |
| Group merging           | Previously distinct groups combine into larger aggregations                |
| Behavioural transitions | The population changes from one form of collective organisation to another  |

## Limitations

_ShoalSim_ is an exploratory computational model, rather than a validated predictive model of fish behaviour, and has the following limitations:

- Movement is restricted to two dimensions
- Individuals share identical behavioural parameters
- Movement speed is constant in the baseline schooling model
- Behavioural rules are simplified abstractions of biological processes
- Perception is represented through distance and angular restrictions
- Hydrodynamic interactions are not modelled
- Repulsion does not guarantee physical collision avoidance
- Enclosed boundary interactions are geometric rather than behavioural
- Environmental influences such as currents and food availability are not represented
- Model parameters have not been calibrated or validated against observations of particular species

These  do not prevent the model from being useful for investigating the emergence of collective organisation but they do establish the scope within which its results should be interpreted.

## References

1. Couzin, I. D., Krause, J., James, R., Ruxton, G. D. and Franks, N. R. (2002). Collective memory and spatial sorting in animal groups. *Journal of Theoretical Biology*, 218(1), 1–11. [https://doi.org/10.1006/jtbi.2002.3065](https://doi.org/10.1006/jtbi.2002.3065), [https://case.edu/affil/sigmaxi/documents/collectiveMemoryAndSpatialSortingInAnimalGroups_CouzinKrauseJamesRuxtonFranks.pdf](https://case.edu/affil/sigmaxi/documents/collectiveMemoryAndSpatialSortingInAnimalGroups_CouzinKrauseJamesRuxtonFranks.pdf)

2. Aoki, I. (1982). A simulation study on the schooling mechanism in fish. *Bulletin of the Japanese Society of Scientific Fisheries*, 48(8), 1081–1088. [https://doi.org/10.2331/suisan.48.1081](https://doi.org/10.2331/suisan.48.1081)

3. Reynolds, C. W. (1987). Flocks, herds and schools: A distributed behavioral model. *ACM SIGGRAPH Computer Graphics*, 21(4), 25–34. [https://doi.org/10.1145/37401.37406](https://doi.org/10.1145/37401.37406)

4. NumPy Developers. Random Generator. *NumPy Documentation*. [https://numpy.org/doc/stable/reference/random/generator.html](https://numpy.org/doc/stable/reference/random/generator.html)

5. GROMACS Developers. Periodic boundary conditions. *GROMACS Reference Manual*. [https://manual.gromacs.org/documentation/current/reference-manual/algorithms/periodic-boundary-conditions.html](https://manual.gromacs.org/documentation/current/reference-manual/algorithms/periodic-boundary-conditions.html)
