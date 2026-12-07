<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/shoal-sim.png"
       alt="ShoalSim displaying 100 simulated fish exhibiting milling behaviour"
       width="100%">
  <br>
  <em>ShoalSim displaying 100 simulated fish exhibiting milling behaviour,
      forming a rotating aggregation around a relatively open central region.</em>
</p>

_ShoalSim_ is an interactive, agent-based simulation of collective behaviour in fish shoals and schools, developed in Python with a PySide6 graphical user interface.

Rather than prescribing the behaviour of a shoal as a whole, the simulation models the behaviour of individual fish responding to their neighbours according to a relatively small set of behavioural rules. Through these interactions, complex patterns of collective organisation can emerge, including disordered aggregation, milling and polarised schooling.

The application provides a configurable simulation environment in which users can explore how individual behavioural rules, movement constraints, perception, environmental boundaries and random variation influence collective behaviour.

## Scientific Background

_ShoalSim_ implements a two-dimensional adaptation of the three-zone model of collective animal behaviour described by Couzin et al. (2002), in which individuals respond to neighbouring fish through three principal behavioural mechanisms:

| Mechanism   | Description                                              |
| ----------- | -------------------------------------------------------- |
| Repulsion   | Avoiding excessive proximity to neighbouring individuals |
| Orientation | Adjusting direction to match neighbouring individuals    |
| Attraction  | Moving towards neighbouring individuals                  |

Repulsion takes precedence whenever a neighbouring fish is within the repulsion zone. Otherwise, orientation and attraction contribute equally to the preferred direction of movement when both are present.

The model extends these schooling mechanisms to incorporate predator avoidance, drawing on research by Vabø & Nøttestad (1997), Zheng et al. (2005), Herbert-Read et al. (2015) and Pertzelan et al. (2023).

| Mechanism                             | Description                                                                            |
| ------------------------------------- | -------------------------------------------------------------------------------------- |
| Local predator detection              | Detecting a predator within an individual's detection radius                           |
| Directional predator avoidance        | Developing a steering preference away from a detected predator                         |
| Distance-dependent avoidance strength | Increasing the strength of the avoidance response as a predator approaches             |
| Escape speed                          | Temporarily increasing swimming speed in response to a threat                          |
| Social transmission                   | Responding to escape behaviour exhibited by neighbouring individuals                   |
| Reaction latency                      | Introducing a delay before responding to socially transmitted escape cues              |
| Recovery                              | Gradually returning to normal swimming speed when escape stimuli are no longer present |

These mechanisms operate at the individual level, allowing collective antipredator behaviour to emerge through local interactions rather than through explicitly prescribed school-level manoeuvres.

Whilst the behavioural principles are informed by published scientific research, their mathematical representation and integration into the existing schooling model incorporate modelling choices specific to _ShoalSim_. The application does not attempt to reproduce any single published predator-avoidance model in its entirety.

The application is intended as a tool for exploring the emergence of collective behaviour and conducting reproducible computational experiments, rather than as a validated predictive model of the behaviour of any particular fish species.

### References

Scientific referencs are provided in the [[References|References]] page.

## Documentation

The following pages provide further information about the simulation, its scientific foundations and its use as a tool for investigating collective behaviour.

| Page                   | Description                                                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [The Model](The-Model) | A detailed description of the underlying simulation model, including behavioural zones, perception, random angular variation, movement and environmental boundaries |
