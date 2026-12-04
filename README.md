# SS-TP3: Brownian motion

Assignment 3 of Simulación de Sistemas (System Simulation) at ITBA, first semester of 2021.

Event-driven molecular dynamics simulation of Brownian motion: one big particle among 140 small ones in a 6 x 6 box
with elastic collisions. The experiments measure collision frequency and times between collisions, the speed
distribution, the trajectory of the big particle at three temperatures, and the mean squared displacement of the big
particle and of a small one. The assignment statement is in `TP3_Enunciado.pdf`.

Authors (from the git history): Agustín Roca ([@AgustinRoca](https://github.com/AgustinRoca)) and
[@gbarbieripederiva](https://github.com/gbarbieripederiva).

**Status:** finished coursework, not maintained.

## Requirements

- A JDK (tested with Temurin 17)
- GNU Make and bash
- Python 3.10 or newer for the plots (pinned in `requirements.txt`)
- ffmpeg, only to save the animation as `.avi`

## Build and run

The Java programs read and write `./data`, so run them from the repository root.

```bash
make compile
make init         # writes a random initial configuration to data/initialSetup.txt
make run          # simulates 15 s (or until the big particle hits a wall) and writes data/output.txt
make experiment   # runs the experiments and writes data/testResults/*.txt
```

Parameters (number of particles, radii, masses, speeds, times) are constants at the top of
`InitialConfigurationGenerator`, `SimulationApp` and `ExperimentGenerator`.

## Plots

```bash
visualization/installMatplot.sh   # creates visualization/.env with the dependencies
make visualizer                   # animates data/output.txt and saves it to visualization/animations
make graph1                       # collisions per second and time between collisions
make graph2                       # speed distribution
make graph3                       # big particle trajectory at different temperatures
make graph4                       # mean squared displacement
```

## Layout

| Folder | Contents |
| --- | --- |
| `src/main/java/ar/edu/itba/brownian` | Initial configuration, event-driven simulation and experiments |
| `src/main/java/ar/edu/itba/brownian/models` | Particles and collision types |
| `visualization` | Animation and experiment plots in matplotlib |

## License

[MIT](LICENSE)
