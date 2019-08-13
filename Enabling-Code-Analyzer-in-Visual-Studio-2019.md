## Enabling Code-Analyzer in Visual Studio 2019:

1. Install **Microsoft Code Analysis 2019**

https://marketplace.visualstudio.com/items?itemName=VisualStudioPlatformTeam.MicrosoftCodeAnalysis2019

2. Check C#-Language options

Open Visual Studio -> Tools -> Options -> Text Editor:
 - C#    -> Advanced -> enable option "**Enable full solution analysis**"
 - Basic -> Advanced -> enable option "**Enable full solution analysis**"


**Run Code-Analyzer from Command Promt:**

Open **Developer Command Promt**,  go to project folder, enter command:

`msbuild SignNow.Net.csproj /target:rebuild /verbosity:minimal`
