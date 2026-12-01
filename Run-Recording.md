_ShoalSim_ provides the ability to record simulation state as a simulation progresses and export the resulting data to a self-contained JSON file for subsequent analysis. This facility is intended to provide the foundation for quantitative analysis of collective behaviour, including the emergence, persistence and transition of different shoaling and schooling behaviours.

## Run Recording File Format

Run recordings are exported as JSON files containing four principal sections:

| Section  | Description                                                                                         |
| -------- | --------------------------------------------------------------------------------------------------- |
| Metadata | Identifies the file type, recording schema version and simulation model version                     |
| Settings | Contains the settings used to run the simulation                                                    |
| Coverage | Start and end steps, recording interval and whether collection was interrupted                      |
| Samples  | An ordered collection of simulation snapshots, each containing the state of every fish at that step |

The state of an individual fish consists of:

| Value      | Description                                     | Units                                                       |
| ---------- | ----------------------------------------------- | ----------------------------------------------------------- |
| X position | Horizontal position within the simulation arena | Body lengths                                                |
| Y position | Vertical position within the simulation arena   | Body lengths                                                |
| Heading    | Direction of movement                           | Radians, measured counterclockwise from the positive X-axis |

Each fish keeps the same index throughout the recording, allowing the movement and orientation of individual fish to be examined across successive snapshots.

## Recording Settings

The _Run Recording_ settings provide the following controls:

| Setting            | Default | Description                                                          |
| ------------------ | ------- | -------------------------------------------------------------------- |
| Recording interval | 10      | The number of simulation steps between successive recorded snapshots |
| Record run         | Enabled | Determines whether simulation snapshots are collected during the run |

When recording is enabled, the application collects snapshots of the simulation state at the specified interval. The initial state, at step 0, is always captured. When it's disabled, the simulation runs as normal but snapshots aren't stored.

The choice of recording interval depends on the what behaviour is being investigated and the resolution required for subsequent analysis. The following are suggested, illustrative values:

|    Interval | Potential use                                                                                          |
| ----------: | ------------------------------------------------------------------------------------------------------ |
|           1 | Detailed investigation of individual movements, rapid behavioural changes and full-resolution analysis |
|        5–10 | General-purpose investigation of collective behaviour and transitions                                  |
|       20–50 | Longer simulations where broader behavioural patterns are of primary interest                          |
| 100 or more | Coarse sampling of long-term simulation behaviour                                                      |

It should be noted that the elapsed simulated time between snapshots is determined by both the recording interval _and_ the configured simulation time step:

```
Sampling Period = Recording Interval × Simulation Time Step
```

For example, if the simulation time step is 0.05 seconds:

| Recording Interval | Simulated Time Between Snapshots |
| -----------------: | -------------------------------: |
|                  1 |                     0.05 seconds |
|                  5 |                     0.25 seconds |
|                 10 |                     0.50 seconds |
|                 50 |                     2.50 seconds |
|                100 |                     5.00 seconds |

## Recording a Simulation

Use the following workflow to create a run recording:

1. Configure the simulation using the model settings or by loading an existing settings preset
2. Ensure that _Record run_ is enabled
3. Set the required recording interval
4. Reset the simulation to apply the configuration and initialise a new recording
5. Start the simulation
6. Wait for the required number of steps or until the behaviour of interest has been observed
7. Click _Pause_ (optional) and then _Save_ in the main toolbar
8. Choose a filename and destination in the _Save Run Recording_ dialog

The resulting JSON file can be retained for subsequent analysis.

If a simulation is paused, the recording will pause and then continue when it's resumed. Similarly, changing the playback speed and changing the target frame rate does not affect the recording. In contrast, using the _Reset_ option will clear the current recording.
