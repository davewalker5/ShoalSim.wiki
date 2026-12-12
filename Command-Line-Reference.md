| Short form | Long form                    | Default             | Description                                                                                           | Section                    |
| ---------- | ---------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------- |
| `-h`       | `--help`                     | -                   | Show command line help                                                                                | -                          |
| `-s`       | `--simulate`                 | -                   | Run the simulation stage                                                                              | [[Command Line Interface]] |
| `-a`       | `--analyse`                  | -                   | Run the analysis stage                                                                                | [[Command Line Interface]] |
| `-e`       | `--experiment`               | -                   | Peform experiment analysis                                                                            | [[Experiment Analysis]]    |
| `-sp`      | `--simulation-preset`        | -                   | Path to the simulation preset JSON file                                                               | [[Command Line Interface]] |
| `-du`      | `--duration`                 | -                   | Duration of the simulation, in simulation seconds                                                     | [[Command Line Interface]] |
| `-rr`      | `--run-recording`            | -                   | Path to the run recording JSON file to write or read                                                  | [[Command Line Interface]] |
| `-ap`      | `--analysis-preset`          | -                   | Path to the analysis preset JSON file                                                                 | [[Command Line Interface]] |
| `-as`      | `--analysis-spreadsheet`     | -                   | Destination for the analysis spreadsheet                                                              | [[Command Line Interface]] |
| `-dc`      | `--density-chart`            | -                   | Optional destination for the density charts image                                                     | [[Command Line Interface]] |
| `-ch`      | `--chart-png CHART FILE`     | -                   | Export a Charts tab selection to PNG. Repeat for multiple exports                                     | [[Command Line Interface]] |
| `-lc`      | `--list-charts`              | -                   | Print chart names and exit                                                                            | [[Command Line Interface]] |
| `-ef`      | `--experiment-`              | .                   | The path to the experiment folder containing the numbered run folders                                 | [[Experiment Analysis]]    |
| `-va`      | `--validate`                 | -                   | Validate inputs, print settings and diagnostics                                                       | [[Experiment Analysis]]    |
| `-an`      |                              | -                   | Run the experiment analysis and generate the HTML report and companion JSON file                      |
| `-as`      | `--analysis-spreadsheet`     | analysis.xlsx       | Per-run workbook filename                                                                             | [[Experiment Analysis]]    |
| `-rf`      | `--report-folder`            | experiment-analysis | Output folder for the HTML and JSON                                                                   | [[Experiment Analysis]]    |
| `-th`      | `--threshold`                | 120                 | Settling threshold in simulated seconds - only samples after this point contribute to the analysis    | [[Experiment Analysis]]    |
| `-at`      | `--aggregation-threshold`    | 0.90                | Fraction of all fish that are in groups                                                               | [[Experiment Analysis]]    |
| `-dgt`     | `--dominant-group-threshold` | 0.50                | Fraction of all fish that are in the largest group                                                    | [[Experiment Analysis]]    |
| `-ot`      | `--order-threshold`          | 0.70                | Establishment of group-weighted polarisation and rotational order                                     | [[Experiment Analysis]]    |
| `-olt`     | `--order-loss-threshold`     | 0.50                | Loss of established group-weighted polarisation and rotational order                                  | [[Experiment Analysis]]    |
| `-mp`      | `--milestone-persistence`    | 2.0 s               | Time between the first and last consecutive qualifying observations required to confirm entry or loss | [[Experiment Analysis]]    |
