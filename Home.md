Welcome to the SOEN341_Team_Project wiki!

## Formatting style:
* C# code
  * Private variables use _ before the name
  * Pascal case use for compound name variables
  * Will be following Microsoft [Code quality rules](https://docs.microsoft.com/en-ca/dotnet/fundamentals/code-analysis/quality-rules/?view=vs-2022)
  * The rules and naming convention will be enforced using [Roslyn analyzers](https://github.com/dotnet/roslyn-analyzers) (The analyzer is included by default in .NET5)
  * [StyleCopAnalyzer](https://github.com/DotNetAnalyzers/StyleCopAnalyzers) will also be used for additional rule integrity


## Code templating
* DTO (Data transfer object) will be used whenever the data needs to be sent to the front-end to ensure data safety
* Models will only be used in the back-end DB interactions
* Interfaces will be used whenever possible in order to simplify testing and ensure proper implementations

Architectural Diagram

![](https://github.com/kaosalrim/SOEN341_Team_Project/blob/main/Wiki_images/architecture%20diagram-Page-1.drawio%20(1).png)