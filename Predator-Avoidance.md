<p align="center">
    <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/predator.png" alt="Predator pursuit in ShoalSim with the predator shown in red" width="100%">
  <br>
  <em>Predator pursuit in ShoalSim with the predator shown in red</em>
</p>

Introducing a predator provides a way to investigate how a school responds to a threat without prescribing a coordinated response for the school as a whole. The rules, below, draw on research into fish schooling and antipredator behaviour:

| Rule | Behaviour                               | References                                                           |
| ---- | --------------------------------------- | -------------------------------------------------------------------- |
| P1   | Local predator detection                | Vabø & Nøttestad <sup>[1]</sup>                                      |
| P2   | Directional predator avoidance          | Vabø & Nøttestad <sup>[1]</sup>; Pertzelan et al. <sup>[4]</sup>     |
| P3   | Distance-dependent avoidance strength   | Vabø & Nøttestad <sup>[1]</sup>; Zheng et al. <sup>[2]</sup>         |
| P4   | Temporary increase in swimming speed    | Herbert-Read et al. <sup>[3]</sup>                                   |
| P5   | Social transmission of escape behaviour | Herbert-Read et al. <sup>[3]</sup> ; Pertzelan et al. <sup>[4]</sup> |
| P6   | Reaction latency                        | Pertzelan et al. <sup>[4]</sup>                                      |
| P7   | Recovery and return to schooling        | Herbert-Read et al. <sup>[3]</sup> ; Pertzelan et al. <sup>[4]</sup> |

It should be noted that no freely accessible full-text version of Zheng et al. <sup>[2]</sup> has been found so its contribution to the rules is based solely on the publicly available abstract and introduction.

## Scientific Background

Vabø and Nøttestad [1] provide the starting point for individual predator avoidance. Their cellular automaton model of herring explores the balance between attraction to other fish and escape from predators, distinguishing perception length from panic distance and producing collective patterns including school splitting and joining.

Zheng et al. [2] explores switching between ordinary schooling, cooperative escape and individual escape behaviour. Herbert-Read et al. [3] combine experimental observations of Pacific blue-eyes (_Pseudomugil signifer_) responding to a simulated attack with modelling of escape-wave propagation. Pertzelan et al. [4] investigate how direct and socially transmitted escape responses can generate shimmering waves in simulated schools.

_ShoalSim_ draws on these mechanisms without attempting to reproduce any one published model in its entirety.

## P1 — Local Predator Detection

An individual fish responds directly to a predator only when the predator is within its detection radius, measured from the individual fish rather than the centre of the school. At and beyond the radius the direct contribution is zero. Out-of-range fish can still respond to changes in nearby fish through ordinary schooling.

Vabø and Nøttestad [1] distinguish the distance over which herring perceive their surroundings from the distance at which a predator triggers a panic reaction. _ShoalSim_ implements a circular detection region as a simplified version of that principle.

<p align="center">
    <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/predator-detection.svg" alt="Local detection and the direction of an individual escape response" width="100%">
  <br>
  <em>Local detection and the direction of an individual escape response</em>
</p>

## P2 — Directional Predator Avoidance

Vabø et al <sup>[1]</sup> describe an escape/attraction trade-off and Pertzelan et al. <sup>[4]</sup> describe a direct predator-response mechanism. Taken together, the support an individual escape preference such that on detecting a predator a fish develops a steering preference away from it, acting alongside its existing schooling behaviours.

_ShoalSim_ implements this as the unit vector `P` pointing from _p_ towards _f_, where _f_ is the position of the fish and _p_ that of the predator. The strength of the steering preference is controlled by P3.

## P3 — Distance-Dependent Avoidance Strength

Vabø et al. <sup>[1]</sup> proposed that detecting a predator and experiencing an urgent need to escape are distinct aspects of behaviour while Zheng et al. <sup>[2]</sup> proposed that the relative importance of schooling and predator avoidance changes in response to a threat.

In the absence of a predator, _ShoalSim_ gives repulsion priority whenever a neighbour is in the repulsion zone, otherwise, it normalises the alignment and cohesion vectors individually and adds them, giving them equal weight when both are present:

$$
\mathbf{F}_{\text{school}} =
\begin{cases}
\mathbf{R} & \text{if repulsion is required}\\
\hat{\mathbf{A}}+\hat{\mathbf{C}} & \text{otherwise}
\end{cases}
$$

Predator avoidance adds a weighted unit vector to the schooling preference:

$$
F = \mathbf{F}_{\text{school}} + w_{\text{d}} × \hat{\mathbf{P}}
$$

Here $\hat{\mathbf{P}}$ is the unit vector for the escape direction and $w_d$ is the distance-dependent weight:

$$
w(d) = k \times \left[\max\left(0, 1-\frac{d}{R}\right)\right]^n
$$

where:

- `d` is the distance between fish and predator
- `R` is the detection radius
- `k` is the maximum avoidance weight
- `n` controls the shape of the response

$\frac{d}{R}$ normalises the predator distance and subtracting this from 1 therefore gives a weight that increases as the predator approaches. Taking $\max\left(\right)$ addresses the issue of the result being negative if `d` > `R`. The exponent, `n`, controls how rapidly the avoidance response strengthens as a predator approaches with a value of 1 giving a linear response.

<p align="center">
    <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/avoidance-weight.svg" alt="Illustrative response curves, normalised by the maximum weight" width="100%">
  <br>
  <em>Illustrative response curves, normalised by the maximum weight</em>
</p>

## P4 — Escape Speed

In the experiments described by Herbert-Read et al. <sup>[3]</sup>, early responders accelerated and changed direction, initiating collective escape and the direct-response model due to Pertzelan et al. <sup>[4]</sup> also incorporates accelerated swimming.

_ShoalSim_ implements escape speed multiplier and acceleration parameters to support this concept:

| Setting                 | Preset field              | Default | Supported range  |
| ----------------------- | ------------------------- | ------: | ---------------- |
| Escape speed multiplier | `escape_speed_multiplier` |       2 | 1–10             |
| Escape acceleration     | `escape_acceleration`     | 4 BL/s² | 0.001–1000 BL/s² |

At the start of each step, a fish inside the detection radius from a predator accelerates by at most the configured acceleration times the time step with its speed capped at normal speed times the multiplier. At or beyond the radius, direct acceleration stops. The fish can still respond to a social cue under P5 or retain a declining speed boost under P7.

## P5 — Social Transmission of Escape Behaviour

A fish need not detect the predator itself to respond to a threat but may react to nearby fish displaying conspicuous changes in movement. Herbert-Read et al. <sup>[3]</sup> reported that the movements of a small initial group of responders generated a travelling density disturbance and collective turning while Pertzelan et al <sup>[4]</sup> noted that copying the velocity of an informed neighbour enabled the escape response to spread through the simulated school.

_ShoalSim_ provides _social response_ parameters to support this copied behaviour. A neighbour qualifies as an escape cue if, in the last completed simulation step, it swam faster than normal, met the configured speed threshold and turned at or above the configured turn-rate threshold. Turn rate is measured by taking the smaller angle between the fish’s starting and ending headings and dividing it by the length of the step. This gives the turn rate in degrees per second.

If social response is enabled, the application applies these rules in three steps:

| Step                            | Description                                                                                                                                                                                                                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Look for a cue                  | A fish considers neighbours it can see within its outer attraction radius, the outer edge of its usual interaction range. A neighbour qualifies only if it meets both the speed and turn conditions we just discussed                                                                      |
| Pick one neighbour              | The fish selects the nearest qualifying neighbour, then uses the lower fish index if distances are equal, so ties are resolved consistently                                                                                                                                                |
| Copy its direction and speed up | The fish takes the direction the neighbour is swimming in, adds it to its usual schooling preferences, and turns within its normal turn limit. The Social steering weight controls how strongly that copied direction pulls. The fish also accelerates towards its own P4 escape-speed cap |

For example, suppose ordinary schooling would steer a fish north, but the neighbour it copies is swimming east. Adding that cue pulls the fish’s preferred direction eastward. A higher weight pulls it further towards east.

<p align="center">
    <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/escape-wave.svg" alt="Conceptual sequence of local information transfer with the response propagating through the school" width="100%">
  <br>
  <em>Conceptual sequence of local information transfer with the response propagating through the school</em>
</p>

## P6 — Reaction Latency

Pertzelan et al's <sup>[4]</sup> copy-response mechanism includes a reaction delay, and the study's sensitivity analysis linked longer delays to slower propagation in that model. _ShoalSim_ implements a reaction latency to support this, applying it to both the copied heading and the speed boost:

- A fish starts waiting as soon as it selects a neighbour whose movement meets the speed and turn-rate thresholds
- The same neighbour must remain selected and meet both thresholds at every step throughout the wait
- If the neighbour stops qualifying or the fish selects a different neighbour, the fish discards the original cue and resets its timer
- If a lost cue returns, the fish starts the full wait again, even if the cue comes from the same neighbour
- If the selected neighbour changes direction while still qualifying, the fish copies the direction the neighbour is swimming in when the wait ends
- If the fish detects the predator directly, it responds immediately and clears any pending social cue
- If the fish has neither detected the predator nor finished waiting for a qualifying social cue, its swimming speed returns to normal according to the recovery rule described in P7

## P7 — Recovery and Return to Schooling

The experiments reported by Herbert-Read et al. <sup>[3]</sup> describe initial acceleration followed by slowing while Pertzelan et al's model <sup>[4]</sup> includes an evasive state followed by a gradual return to schooling.

When a fish has neither direct detection nor a social cue ready to copy under P6, its speed boost decays linearly from the speed it actually reached, each step without a response subtracting one time step's share of that original boost. The speed reaches normal on the first step at or beyond the recovery time though direct detection or a social cue ready to copy will interrup recovery and reapply escape acceleration from the current speed.

Note that a fish that is still slowing down can provide a social cue if its observed speed and turn rate both qualify.

If _Escape recovery time_ is 0, a fish returns to normal speed as soon as it has neither direct detection nor a social cue ready to copy.

<p align="center">
    <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/escape-recovery.svg" alt="Illustrative speed profile showing acceleration, escape and recovery" width="100%">
  <br>
  <em>Illustrative speed profile showing acceleration, escape and recovery</em>
</p>

## Chase Modes

Once a predator detects fish in any direction at or within its search radius, its behaviour is controlled by the _Pursuit mode_ parameter:

| Mode                | Description                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| Chase nearest group | Pursues the closest detected fish                                                                             |
| Chase largest group | Pursue the nearest member of the group with the most detected fish, with a lone fish counting as a group of 1 |

Ties are resolved by selecting the closer candidate and then the lowest fish index and the shortest distance across periodic boundaries is used to establish the distance.

The predator selects a target on the first simulation step and then at the configured refresh interval rounded up to whole simulation steps. Between refreshes, it follows its selected target while that fish remains within the search radius. If it has no target or its target goes out of range, it swims without steering towards a fish until the next refresh.

It should be noted that no capture rule has been implemented.

## References

1. Vabø, R. & Nøttestad, L. (1997). An individual based model of fish school reactions: predicting antipredator behaviour as observed in nature. *Fisheries Oceanography*, _6_(3), 155–171. [https://doi.org/10.1046/j.1365-2419.1997.00037.x](https://doi.org/10.1046/j.1365-2419.1997.00037.x), [https://www.researchgate.net/publication/227815062_An_individual_based_model_of_fish_school_reactions_Predicting_antipredator_behaviour_as_observed_in_nature](https://www.researchgate.net/publication/227815062_An_individual_based_model_of_fish_school_reactions_Predicting_antipredator_behaviour_as_observed_in_nature)
2. Zheng, M., Kashimori, Y., Hoshino, O., Fujita, K. & Kambara, T. (2005). Behavior pattern (innate action) of individuals in fish schools generating efficient collective evasion from predation. *Journal of Theoretical Biology*, _235_(2), 153–167. [https://doi.org/10.1016/j.jtbi.2004.12.025](https://doi.org/10.1016/j.jtbi.2004.12.025), [https://pubmed.ncbi.nlm.nih.gov/15862586/](https://pubmed.ncbi.nlm.nih.gov/15862586/)
3. Herbert-Read, J. E., Buhl, J., Hu, F., Ward, A. J. W. & Sumpter, D. J. T. (2015). Initiation and spread of escape waves within animal groups. *Royal Society Open Science*, _2_, 140355. [https://doi.org/10.1098/rsos.140355](https://doi.org/10.1098/rsos.140355), [https://pmc.ncbi.nlm.nih.gov/articles/PMC4448869/](https://pmc.ncbi.nlm.nih.gov/articles/PMC4448869/)
4. Pertzelan, A., Ariel, G. & Kiflawi, M. (2023). Schooling of light reflecting fish. *PLOS ONE*, _18_(7), e0289026. [https://doi.org/10.1371/journal.pone.0289026](https://doi.org/10.1371/journal.pone.0289026)
