The command-line interface (CLI) supports running simulations and analysis of recorded simulation data without opening the graphical user interface. It supports three workflows:

- Running a simulation and saving a run recording
- Analysing an existing run recording and exporting the results
- Running a simulation and immediately analysing the resulting recording

## Getting Started

Once the ShoalSim package is installed, the CLI can be invoked using:

```bash
shoalsim-cli --help
```

Alternatively, from a Python environment in which ShoalSim can be imported, use:

```bash
python -m shoalsim.cli --help
```

Both forms provide access to the same command-line interface. The `--help` option displays the available arguments. The examples on this page use `shoalsim-cli`.

## Command-line arguments

Each of the following arguments has a short and a long form. You can use either form, or a mixture of the two.

| Short form | Long form             | Description                                          |
| ---------- | --------------------- | ---------------------------------------------------- |
| `-S`       | `--simulate`          | Run the simulation stage                             |
| `-A`       | `--analyse`           | Run the analysis stage                               |
| `-p`       | `--simulation-preset` | Path to the simulation preset JSON file              |
| `-t`       | `--duration`          | Duration of the simulation, in simulation seconds    |
| `-r`       | `--run-recording`     | Path to the run recording JSON file to write or read |
| `-a`       | `--analysis-preset`   | Path to the analysis preset JSON file                |
| `-o`       | `--spreadsheet`       | Destination for the analysis workbook                |
| `-d`       | `--density-png`       | Optional destination for the density charts image    |

Specify `--simulate`, `--analyse`, or both to select the stages to run. The arguments required depend on the selected stages:

| Argument          | Simulation only   | Analysis only    | Both stages                   |
| ----------------- | ----------------- | ---------------- | ----------------------------- |
| Simulation preset | Required          | —                | Required                      |
| Duration          | Required          | —                | Required                      |
| Run recording     | Required (output) | Required (input) | Required (output, then input) |
| Analysis preset   | —                 | Required         | Required                      |
| Spreadsheet       | —                 | Required         | Required                      |
| Density PNG       | —                 | Optional         | Optional                      |

## Running a Simulation

To run a simulation, supply a simulation preset, the required duration and a destination for the run recording. For example, to run a simulation for 60 simulation seconds using `simulation.json` and save the recording to `run.json`:

```bash
shoalsim-cli --simulate --simulation-preset simulation.json --duration 60 --run-recording run.json
```

The simulation preset defines the model configuration, including its recording interval. Note that the duration must be sufficient to capture at least one model step for output to the run recording.

## Analysing a Run Recording

The analysis stage requires a rn recording file, an analysis preset and a destination for the analysis output:

For example:

```bash
shoalsim-cli --analyse --run-recording run.json --analysis-preset analysis.json --spreadsheet results.xlsx
```

The analysis preset specifies the configuration used for the analysis and a given recording can be analysed using different presets to assess the impact of the analysis settings without needing to re-run the simulation. In this case,  different output files should be specified to avoid later analyses overwriting the results of earlier ones.

Optionally, the density charts may be exported alongside the analysis workbook by specifying `--density-png`:

```bash
shoalsim-cli --analyse --run-recording run.json --analysis-preset analysis.json --spreadsheet results.xlsx -density-png density.png
```

This produces two output files:

- `results.xlsx` — the analysis workbook.
- `density.png` — a side-by-side image of the occupancy and mean-density charts, including their respective colour scales.

The density sample range is determined by the analysis preset. Its start and end sample numbers are one-based: sample 1 is the first recorded sample, which is the initial state for a recording produced by the CLI. Both endpoints must be within the number of samples in the recording. If the start or end is omitted, it defaults to the first or last recorded sample respectively.

**Note:** The selected density sample range applies only to the optional density PNG. The analysis workbook covers the entire recording.

## Running simulation and analysis together

To perform both stages in a single command, specify both `--simulate` and `--analyse`, together with the arguments required by each stage:

```sh
shoalsim-cli --simulate --analyse --simulation-preset simulation.json --duration 60 --run-recording run.json --analysis-preset analysis.json --spreadsheet results.xlsx
```

Using short-form arguments, and optionally exporting the density charts:

```sh
shoalsim-cli -S -A -p simulation.json -t 60 -r run.json -a analysis.json -o results.xlsx -d density.png
```

The simulation stage runs first and writes the run recording to `run.json`. The analysis stage then reads that newly created recording and exports the workbook and, if requested, the density image.

The recording remains available for subsequent analysis independently of the original simulation.

## Exit Codes and Error Handling

The CLI returns an exit code that can be used by scripts and automated workflows to determine whether a command completed successfully:

| Exit code | Meaning                          |
| --------- | -------------------------------- |
| `0`       | Successful completion            |
| `1`       | A stage failed                   |
| `2`       | Incorrect command-line arguments |
| `130`     | Execution was interrupted        |

If a later stage fails, files successfully written by an earlier stage remain available. For example, if the simulation completes and the subsequent analysis fails, the saved run recording can be used to retry the analysis without re-running the simulation.
