The local project runtime is controlled by the "azureFunctions.projectRuntime" setting in VS Code (located in `.vscode/settings.json` at the root of your repo). It's used to display templates when creating a new trigger and to validate the runtime when deploying to Azure. The currently supported runtimes are:

|VS Code Setting|Version|Status|.NET Version|Supported OS's|
|---|---|---|---|---|
|~3|3.x|Generally Available (GA)|.NET Core 3.1|Windows, Mac, and Linux|
|~2|2.x|Generally Available (GA)|.NET Core 2.2|Windows, Mac, and Linux|
|~1|1.x|Generally Available (GA)|.NET Framework 4.6|Windows|

It is highly recommended to use the same version of the runtime installed on your machine as the VS Code setting.

[See here](https://docs.microsoft.com/azure/azure-functions/functions-versions) for more information.