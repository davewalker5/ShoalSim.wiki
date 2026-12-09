## Spatial Group Identification

Group membership is calculated on each recorded sample step and is based on connectivity, as determined using the _group distance_ parameter configured in the Analysis Settings dialog:

- A group must contain at least two fish
- Two fish are considered connected if the distance between them is less than or equal to the configured group distance
- If an individual is connected to a second individual, which is itself connected to a third, all three individuals belong to the same group, even if the first and third individuals are separated by more than the configured group distance

In a simulation with periodic boundaries, the shortest wrapped distance between individuals is used, allowing fish on opposite edges of the arena to belong to the same group.

## Group Identity

Whilst spatial group identification determines which groups exist at a particular point in time, group identity allows those groups to be tracked throughout a recording.

### Identifying Groups

Each fish has its own persistent identity, allowing the application to track its group membership throughout a recording. At each recorded step, the application:

- Identifies groups afresh, based on the current positions of the fish and the configured group distance
- Examines the membership of each newly identified group to determine which groups its constituent fish belonged to at the previous recorded step
- Uses this information to establish relationships between the previous and current groups
- Determines which existing group identifiers should be retained, which should be retired and where new identifiers are required

A group identified at the current recorded step that contains members of a previously identified group in the immediately preceding recorded step is referred to as a _successor group_ of that previous group. A previous group may have multiple successor groups, and a successor group may contain fish from multiple previous groups. This allows the application to account for mergers, splits and other changes in group membership occurring simultaneously.

It is the continuity of group membership, rather than the continuity of the group's spatial position, geometry or collective behaviour, that provides the basis for persistent group identity.

### Assignment and Retention of Group Identifiers

The following conventions govern the assignment and retention of group identifiers:

- A newly identified group that does not inherit an existing identifier receives a new identifier, e.g. G1, G2, G3
- If no successor group inherits an existing group identifier at the next recorded step, that identifier is retired. Retired identifiers are not reused, even if the same fish subsequently regroup
- When groups merge, the resulting group normally retains the identifier of the largest contributing group
- When a group splits, the original identifier is normally retained by the largest resulting group
- Where mergers, splits and other membership changes occur simultaneously, identifiers are allocated according to the continuity of fish membership between previous and resulting groups
- Each existing identifier can be inherited by only one successor group
- Groups unaffected by these changes retain their existing identifiers

In more complex situations, a previous group preferentially passes its identity to the largest successor group to which it is the main contributor. If it is not the main contributor to any of its successor groups, it favours the successor that contains the greatest number of its former members. Where multiple previous groups would otherwise pass their identifiers to the same successor, priority is given to the largest previous group, with the lowest identifier used to resolve a tie.

### Influence of the Group Distance Setting

Both group membership and persistent group identity are dependent on the _group distance_ analysis setting:

- Increasing the group distance allows more widely separated individuals to be connected
- This may result in previously distinct groups being combined
- Decreasing it may result in groups being subdivided or individuals no longer being considered part of a group

As a result, the group distance affects:

- The number and size of identified groups
- Group membership and identity histories
- Group geometry and collective motion measurements
- Inter-group relationship measurements
- Detected structural and behavioural events

The group distance is an analysis parameter, not a simulation parameter, so changing it does not alter the recorded behaviour of the fish, only how their spatial organisation is identified and analysed.

For meaningful comparisons between experimental runs, a consistent group distance should be used unless the influence of the group distance itself is the subject of investigation.
