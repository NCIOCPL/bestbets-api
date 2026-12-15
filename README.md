# bestbets-svc
## Build

Install the .NET 10 SDK (10.0.100 or a later 10.0 SDK). The SDK is selected by `global.json`.

For IIS deployment, install the .NET 10 Hosting Bundle on the server before deploying the API.

```
cd bestbets-api

# install NuGet packages
dotnet restore 
# builds all projects (test are dependent on src)
dotnet build
# runs unit tests (only in tests folder)
dotnet test test/**
# Run code coverage 
# (../../lcov is because this will run from the test project...)
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=lcov /p:CoverletOutput=../../lcov test/**
# Publish to publish directory
dotnet publish -c Release -o ../../publish src/NCI.OCPL.Api.BestBets
```


