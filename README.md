# How to Bind Data to the Blazor HeatMap Chart Component

## Project Overview
This sample demonstrates how to bind JSON data to the Syncfusion [Blazor HeatMap Chart](https://www.syncfusion.com/blazor-components/blazor-heatmap-chart) component in a .NET 10 Blazor WebAssembly app. The application renders a HeatMap from an array of objects using the row binding method (`AdaptorType.Table`), with the region names on the X axis and the years on the Y axis.

## Features
- Uses the Syncfusion Blazor `SfHeatMap` component to render the chart.
- Binds JSON data through the `DataSource` property.
- Configures the data binding through `HeatMapDataSourceSettings` with `AdaptorType`, `IsJsonData`, and `XDataMapping`.
- Sets the axis labels through `HeatMapXAxis` and `HeatMapYAxis`.
- Sets the chart title through `HeatMapTitleSettings`.
- Customizes the cell colors through `HeatMapPaletteSettings`.

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 or Visual Studio Code
- .NET 10 SDK

## Installation

### Clone the Repository
```bash
git clone https://github.com/SyncfusionExamples/how-to-bind-data-to-the-blazor-heatmap-chart-component.git
```

### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the project file `BlazorApp_HeatMap.csproj`.
3. Restore the NuGet packages by rebuilding the solution.
4. Build the solution.
5. Run the application using `Ctrl+F5`.
6. Verify that the HeatMap chart is displayed.

**Visual Studio Code**

1. Open the cloned repository folder.
2. In the integrated terminal, restore the NuGet packages:

```bash
dotnet restore
```

3. Run the project:

```bash
dotnet run
```

4. Open the local URL displayed in the terminal and verify that the HeatMap chart is displayed.

## Support and Feedback
- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor HeatMap Chart working with data](https://blazor.syncfusion.com/documentation/heatmap-chart/working-with-data)

## License
This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
