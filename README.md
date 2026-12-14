# Genetic Algorithm with C#

A Windows Forms application that demonstrates a configurable genetic algorithm (GA) for numerical optimization. The application lets you choose a fitness function and configure the population, generation count, crossover and mutation probabilities, variable domain, and optimization direction.

## Requirements

- Windows
- Visual Studio or MSBuild with support for **.NET Framework 4.5**
- The .NET Framework 4.5 targeting/developer pack when building on a machine that does not already have it

The project is a classic, non-SDK-style C# Windows Forms project. It has no third-party NuGet dependencies declared in the project file.

## Build and run

1. Open `GA.sln` in Visual Studio.
2. Select the `Debug` or `Release` configuration.
3. Build the solution.
4. Run the generated `GA.exe` on Windows.

Alternatively, build the solution with a compatible MSBuild installation:

```powershell
msbuild GA.sln /p:Configuration=Release
```

The executable is a desktop application; it is not a command-line tool.

## Included optimization examples

The fitness function is selected in the application and currently contains four examples:

| Selection | Objective | Notes |
| --- | --- | --- |
| Ackley | Minimize | Continuous variables; default dimension is 5. |
| Sum of squares | Minimize | Computes the sum of squared variables. |
| Sine | Minimize or maximize | Uses the first variable only. |
| Production planning | Maximize | Integer, non-negative quantities for doors, tables, and chairs, with a wood-usage constraint. |

For the production-planning example, the objective uses profits of 150, 100, and 500 for the three product quantities. A candidate that exceeds the wood constraint is assigned a fitness value of -1.

## Genetic algorithm settings

The application exposes the following settings in its Windows Forms interface:

- **Population size** and **maximum generations**.
- **Crossover probability** (`Pc`) and **mutation probability** (`Pm`).
- **Minimize / maximize** selection direction.
- Positive-only or positive-and-negative variable domains.
- Integer or decimal genes, domain limit, variable dimension, and decimal rounding precision.
- Optional display of every generation.

The implementation initializes a population, creates offspring using one-point crossover, creates mutated copies, evaluates fitness, and retains the best population for the next generation. The default values in the source are a population of 50, 200 generations, crossover probability 0.9, and mutation probability 0.15; the selected fitness example can adjust some domain settings in the UI.

## Project structure

```text
GA/
├── GA.sln
└── GA/
    ├── GA.csproj
    ├── Program.cs
    ├── Form1.cs
    ├── Form1.Designer.cs
    ├── Form1.resx
    ├── app.config
    └── Properties/
```

- `Program.cs` starts the Windows Forms application.
- `Form1.cs` contains the genetic algorithm, fitness examples, parameter initialization, and result display.
- `Form1.Designer.cs` and `Form1.resx` contain the generated UI and form resources.
- `GA.csproj` defines the .NET Framework 4.5 build configuration.

## Testing and limitations

There is no automated test project or test command in the repository. Validate changes by building the solution and running each fitness example with representative settings.

This is an educational demonstration rather than a general-purpose optimization library. The implementation uses fixed-size population storage and a simple sorting-based selection step. Input validation and parameter-bound checks are limited, so use sensible positive values for population size, dimension, and generation count. Results are stochastic because the application uses random initialization and genetic operators.

## License

See [LICENSE](LICENSE) for the applicable license.
