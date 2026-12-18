Group Dynamics is the analysis of how groups of fish form, move, interact, change their membership and develop collective behaviour over the course of a simulation.

Population-level measurements provide a useful overall picture of collective behaviour, but can conceal significant differences between individual groups. For example, two simulations with similar overall rotational order may contain a single large rotating group or several smaller groups exhibiting quite different patterns of movement and organisation.

These differences can be investigated by tracking individual groups throughout a recording, measuring their characteristics and relationships, and automatically identifying changes in their structure and behaviour.

## Group Behaviour

The _Group Behaviour_ tab in the analysis window displays measurements for individual groups at the currently selected point in the recording, complementing the existing behavioural measurements such as polarisation, rotational order and nearest-neighbour distance.

### Group Geometry

The position and spatial footprint of a group within the arena is described using the following properties:

| Measurement | Description                               | Unit              |
| ----------- | ----------------------------------------- | ----------------- |
| Centre X    | Horizontal coordinate of the group centre | Body Lengths (BL) |
| Centre Y    | Vertical coordinate of the group centre   | BL                |
| X extent    | Overall horizontal width of the group     | BL                |
| Y extent    | Overall vertical height of the group      | BL                |

When calculating the centre position of a group, the aim is to identify a position that is representative of the group as a whole, taking account of the positions of all its constituent fish, and minimising the sum of squared distances provides a mathematically well-defined way of doing this:

- Every fish contributes equally to the calculation
- Squaring distances prevents positive and negative displacements from cancelling each other out
- Fish further from the proposed centre contribute more to the total, drawing the calculated centre towards them

With enclosed boundaries, the position that minimises the sum of squared distances is simply the arithmetic mean of the fish positions. With periodic boundaries, the calculation minimises squared distances using the shortest distance around the periodic boundary.

### Collective Group Motion

Groups may travel across the arena, in which case their motion is characterised by the following metrics:

| Measurement       | Description                                                                   | Unit    |
| ----------------- | ----------------------------------------------------------------------------- | ------- |
| Centre velocity X | Horizontal component of collective movement                                   | BL/s    |
| Centre velocity Y | Vertical component of collective movement                                     | BL/s    |
| Centre speed      | Speed at which the group as a whole is travelling                             | BL/s    |
| Relative speed    | Group speed as a percentage of the current mean swimming speed of its members | %       |
| Heading           | Direction in which the group as a whole is travelling                         | Degrees |

Changes in the position of a group's geometric centre can result from both collective movement and changes in group membership. For example, fish joining one side of a stationary group may shift its calculated centre even though the existing members have not moved.

To isolate collective movement from the effects of membership changes, the application calculates the displacement of each group member relative to its own position at the previous recorded observation, with fish joining or leaving the group excluded from the calculation. These displacements are averaged along each axis to estimate the collective displacement of the group within the arena. Dividing the result by the elapsed simulation time then gives the group's velocity.

The calculation requires at least two fish to retain the same group identifier across the two recorded observations. With fewer than two retained members, the group's motion measurements are unavailable.

In a periodic arena, movement is calculated using the shortest displacement across the connected boundaries. This assumes that fish travel less than half the length of each arena axis between observations. Where two opposite displacements are equally short, the affected motion measurement is unavailable.

### Group and Relative Speed

_Relative speed_ expresses the speed at which a group moves across the arena as a percentage of the average swimming speed of its members.

_Group speed_ or _Centre speed_ is calculated by measuring how far and in which direction each fish has moved between consecutive recorded steps, including only fish that belong to the group at both steps and thereby eliminating apparent movement caused by changes in group membership. Dividing the average displacement along each axis by the elapsed simulation time gives the components of the group's centre velocity. Centre speed is the magnitude of that velocity, expressed in body lengths per second (BL/s).

This group speed is then expressed as a percentage of the average swimming speed of all current members of the group. For example, if the fish within a group swim at an average speed of 4 BL/s and the group as a whole moves at 1 BL/s, its relative speed is 25%.

A group milling in place may have a relative speed close to zero despite its members swimming continuously, because their movements in different directions largely cancel each other out.

Expressing group speed in this way allows comparisons to be made between simulations in which individual fish swim at different speeds.

### Heading

_Heading_ is the direction in which the group as a whole moves between two consecutive recorded steps. It is calculated from the same average movement used to calculate centre speed, using only fish that retained the same group identifier at both steps.

The average movements along the X and Y axes are combined and expressed as a compass bearing in degrees with North at 0°, east at 90°, south at 180° and west at 270°. For example, if the group moves equally far north and east, its heading is 45°.

Heading is unavailable when centre speed cannot be calculated or is below 0.01 BL/s so, for example, a group milling in place may have no reported heading even while its members are actively swimming.

## Relationships Between Groups

The application describes each relationship from the point of view of a reference group, measuring how close another group is, where it lies, and whether the two groups’ movements are bringing them closer together. These measurements help answer different questions. For example, two groups can have fish close to one another even when their centres are far apart.

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/group-dynamics-and-spatial-relationships.svg" alt="Spatial and behavioural relationships between two groups, illustrating centre separation, minimum inter-group distance, collective headings, relative bearing and heading offset. The collective movement of the groups in this example results in a positive closing speed" width="100%">
  <br>
  <em>Spatial and behavioural relationships between two groups, illustrating centre separation, minimum inter-group distance, collective headings, relative bearing and heading offset. The collective movement of the groups in this example results in a positive closing speed</em>
</p>

| Measurement                  | Description                                                                                                                                                                                                                     | Unit    |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Centre separation            | How far apart the groups are when measured from centre to centre                                                                                                                                                                | BL      |
| Minimum inter-group distance | How close the groups come at their nearest points, measured between the closest pair of fish, one from each group                                                                                                               | BL      |
| Relative bearing             | Where the other group lies, expressed as a compass bearing from the reference group’s centre to the other group’s centre                                                                                                        | Degrees |
| Heading offset               | How far the other group lies off the reference group’s direction of travel. For example, if the reference group is heading at 90° and the other group lies at a bearing of 110°, the heading offset is 20°                      | Degrees |
| Closing speed                | How quickly the groups’ collective movements are bringing them together or taking them apart along the line joining their current centres, with a positive value indicating approach and a negative value indicating separation | BL/s    |

### Selecting Neighbouring Groups

| Relationship                     | Question                                                           | Selection Criteria                                                                                                                                   |
| -------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nearest group                    | Which group has a fish closest to any fish in the reference group? | The group with the smallest minimum inter-group distance is selected                                                                                 |
| Group in the direction of travel | Which group is closest ahead?                                      | Considers groups whose centres lie within 30° either side of the reference group’s heading, then selects the one with the smallest centre separation |
| Group with decreasing separation | Which group is closest among those drawing nearer?                 | Considers groups with a positive closing speed, then selects the one with the smallest centre separation                                             |

For example, a travelling group might pass close to the trailing edge of a large group behind it. That group could be its _nearest group_ because of the short distance between individual fish. A second group could be _in the direction of travel_ even if it is moving away, while a third group approaching from the side could be the _group with decreasing separation_. Closing speed determines which groups are approaching while centre separation determines which of those groups is selected, so a more distant group can be closing faster than the one shown.

### Closing Speed

_Closing speed_ describes how quickly the estimated centre velocity of two groups brings them closer together or takes them further apart along the line joining their centres. A positive closing speed means the groups are approaching one another while a negative value means they are moving apart, with zero meaning their movements aren't changing their separation along that line.

## Automated Event Detection

_ShoalSim_ automatically identifies events from the analysis data generated from a recording, allowing potentially interesting periods of a simulation run to be located without reviewing the entire simulation manually. Events fall into two categories:

| Category           | Desciption                                                 |
| ------------------ | ---------------------------------------------------------- |
| Structural events  | Changes in the existence, identity or membership of groups |
| Behavioural events | Changes in measured collective behaviour                   |

Currently, the behavioural event detector determines when rotational order, a possible indicator of milling behavour, is established or lost. 

### Structural events

| Event                | Description                                                            |
| -------------------- | ---------------------------------------------------------------------- |
| Group formation      | A newly identified group appears.                                      |
| Group dissolution    | An existing group ceases to be identified                              |
| Group merger         | Two or more groups combine into one group, meeting the merger criteria |
| Group split          | One group divides into two or more groups, meeting the split criteria  |
| Individual arrival   | A previously ungrouped fish joins a group                              |
| Individual departure | A fish leaves a group and becomes ungrouped                            |
| Individual transfer  | A fish has a different group identifier at the next recorded sample   |

Structural events are identified by comparing persistent group IDs and individual fish membership at consecutive recorded observations.

### Membership Links

_Membership links_ show which groups at consecutive recorded steps share one or more of the same fish, and how many they share. The analysis compares the groups at the two steps and if a group at the earlier step and a group at the later step have at least one fish in common, it records a membership link from the earlier group to the later one. Each link records the two group identifiers and how many of the same individual fish the groups share.

<p align="center">
  <img src="https://github.com/davewalker5/ShoalSim/blob/main/diagrams/group-identity-and-membership-links.svg" alt="Tracking group identity across successive recorded samples. Individual fish retain their original colours, illustrating how membership links and the continuity of individual membership allow group identities to be maintained and mergers and splits to be identified" width="100%">
  <br>
  <em>Tracking group identity across successive recorded samples. Individual fish retain their original colours, illustrating how membership links and the continuity of individual membership allow group identities to be maintained and mergers and splits to be identified</em>
</p>

The identifiers on either end of a link can be the same. For example, if fish 10 and 20 belonged to `G1` at both steps, there is one link from the earlier `G1` to the later `G1`, with two shared fish. If three other fish from the earlier `G1` are now in `G2`, there is a separate link from `G1` to `G2`, with three shared fish.

The group at the earlier step can have links to several groups at the later step, and a group at the later step can have links from several earlier groups.

A link is _outgoing_ when viewed from the earlier group and _incoming_ when viewed from the later group. Together, the links show how many fish the groups share across the two observations.

### Identifying Mergers

Membership links _into_ each group at the current recorded step are used to identify a possible merger when at least two different groups from the previous recorded step have links into the same group and those links meet the criteria below:

- Each link must represent at least two shared fish
- The receiving group must also meet one of these conditions for that link to count:
  - It retained the contributing group’s identifier and the shared fish are members that stayed in the group
  - The contributing group’s identifier disappeared at the current step, and the receiving group now contains at least half of that group’s former members

For example, suppose `G2` keeps its identifier and still contains three of its former members. That gives it one link that counts towards a merger. If `G1` disappears and four of its six former members are now in `G2`, that gives it a second. ShoalSim therefore records a possible merger into `G2`.

At the next recorded step, the analysis checks whether the merger persisted. For each of the links that counted towards the merger, at least two of the shared fish, and at least half of those originally shared, must still be in the receiving group. If every link passes this check, the merger is confirmed but if any link fails it, the merger is marked transient. If the recording ends before the check can be made, the merger remains unverified.

### Identifying Splits

Membership links _out of_ each group at the previous recorded step are used to identify possible splits when that group has links to at least two different groups at the current recorded step that meet the criteria below:

- Each link must represent at least two shared fish
- The resulting group must also meet one of these conditions for that link to count:
  - It kept the original group’s identifier and the shared fish are members that stayed in the group
  - It has a newly assigned identifier, and at least half of its current members came from the original group

For example, suppose four fish from `G1` stay in `G1`, while two others join a newly identified group, `G3`, which has four members in total. The link from `G1` to itself counts because four fish kept the original identifier. The link from `G1` to `G3` also counts because two of `G3`’s four members came from `G1`. ShoalSim therefore records a possible split of `G1`.

At the next recorded step, the analysis checks whether the split persisted. For each link that counted towards the split, at least two of the shared fish, and at least half of those originally shared, must still belong to that link’s resulting group. If every link passes this check, the split is confirmed. If any link fails, the split is marked transient. If the recording ends before the check can be made, the split remains unverified.

### The Rule of Half

As described above, a membership link shows that some of the same fish were present in two groups at consecutive recorded steps. The _rule of half_ helps the analysis decide whether that overlap is large enough to count as evidence of a merger or split. Two fish might make up an entire group or only a small part of one. The rule considers both the number of shared fish and the proportion they represent.

For a merger, the question is:

> Where did the fish from the group that disappeared go?

At least half of that group’s former members must now be in the receiving group so, for example, if three of `G1`’s six fish join `G2` and `G1` disappears, the link passes the rule of half. The size of `G2` is irrelevant here. Using the former size of `G1` lets the application recognise a small group merging into a much larger one.

For a split, the question is:

> Where did the fish in the new group come from?

At least half of the new group’s members must have come from the original group. Two fish breaking away from a group of 100 can pass the rule because they make up all of their new group. If those same two fish are part of a new group of ten, they account for only a fifth of its membership, so the link falls below the threshold.

Half is a practical threshold for interpreting changes between recorded observations. It requires a disappearing group to have sent at least half its fish to one destination for that link to support a merger, or a new group to have drawn at least half its fish from one source for that link to support a split. In both cases, the link must still involve at least two shared fish, and identifying a possible merger or split requires at least two links that meet the relevant criteria.

### Checking Whether Structural Changes Persist

Some structural changes are short-lived. For example, two fish may break away from a group at one recorded step and rejoin it by the next. When the analysis detects a structural change, it checks the next recorded step to see whether that change persisted, with what it looks for depending on the event:

| Event                          | Next Step Observations                                                                                                                                                                                                                                                    |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Formation                      | At least two of the founding members are still in the group under the same identifier                                                                                                                                                                                     |
| Merger or Split                | Every membership link that counted towards the event still has at least two of its original shared fish, and at least half of them in the group that received them                                                                                                        |
| Dissolution                    | The analysis looks for former members regrouping under a new identifier. The dissolution is marked transient if at least two former members regroup and they make up at least half of both the dissolved group and the new group. Otherwise, the dissolution is confirmed |
| Arrival, Departure or Transfer | At least one of the fish involved still has the membership observed when the event was detected. For a departure, that means the fish is still ungrouped                                                                                                                  |

The event description reports whether the change is confirmed, transient or unverified. It should be noted that these observations apply to the next recorded step but how much simulation time that represents depends on the recording interval.

## Rotational Order Detection

Rotational order describes the degree to which fish within a group exhibit coordinated rotation. However, an increase in rotational order may not represent sustained organisation and a decrease may not represent sustained disruption. The observed behaviour must persist across recorded steps to confirm either of those states.

The analysis identifies when rotational order becomes established, when it is lost and when it subsequently recovers using the following analysis parameters:

| Parameter                 | Description                                                      | Default | Minimum | Maximum                 |
| ------------------------- | ---------------------------------------------------------------- | ------- | ------- | ----------------------- |
| Establishment threshold   | Minimum rotational order required to establish the ordered state | 0.70    | 0.0     | 1.0                     |
| Loss threshold            | Value below which established rotational order may be lost       | 0.50    | 0.0     | Establishment threshold |
| Establishment persistence | Time for which the establishment criterion must remain satisfied | 2.0 s   | 0.0     | -                       |
| Loss persistence          | Time for which the loss criterion must remain satisfied          | 2.0 s   | 0.0     | -                       |

It should be noted that while rotational order _may_ characterise milling behaviour a high rotational order measurement alone does not establish that the group has formed a mill. Visual review of the recording is required to confirm this.

Each persistent group is assessed independently. Using the default settings, rotational order must reach or exceed 0.70 at consecutive recorded observations spanning at least 2.0 simulated seconds before establishment is confirmed. A confirmed loss requires consecutive observations below 0.50 spanning at least 2.0 simulated seconds. A group’s established interval can also end at dissolution, an observed split or merger involving the group, or the end of the recording.

Separate establishment and loss thresholds are used to address the limitations of a single threshold, that could produce repeated establishment and loss events if rotational order were to fluctuate slightly round the threshold value.
