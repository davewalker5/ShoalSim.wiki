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

The application is intended as a tool for exploring the emergence of collective behaviour and conducting reproducible computational experiments, rather than as a validated predictive model of the behaviour of any particular fish species.

### Primary Reference

Couzin, I. D., Krause, J., James, R., Ruxton, G. D. and Franks, N. R. (2002). Collective memory and spatial sorting in animal groups. *Journal of Theoretical Biology*, 218(1), 1–11.

[https://doi.org/10.1006/jtbi.2002.3065](https://doi.org/10.1006/jtbi.2002.3065)
[(https://case.edu/affil/sigmaxi/documents/collectiveMemoryAndSpatialSortingInAnimalGroups_CouzinKrauseJamesRuxtonFranks.pdf?utm_source=chatgpt.com)](https://case.edu/affil/sigmaxi/documents/collectiveMemoryAndSpatialSortingInAnimalGroups_CouzinKrauseJamesRuxtonFranks.pdf?utm_source=chatgpt.com)

## Documentation

The following pages provide further information about the simulation, its scientific foundations and its use as a tool for investigating collective behaviour.

| Page                   | Description                                                                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [The Model](The-Model) | A detailed description of the underlying simulation model, including behavioural zones, perception, random angular variation, movement and environmental boundaries |
