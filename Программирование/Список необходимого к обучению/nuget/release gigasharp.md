
dotnet pack --configuration Release 
 dotnet nuget push bin/Release/GigaSharp.0.0.3.nupkg --api-key <NUGET_API_KEY> --source https://api.nuget.org/v3/index.json 