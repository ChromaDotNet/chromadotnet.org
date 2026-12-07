Source: https://chromadotnet.org/libraries/aspire/

[Libraries](https://chromadotnet.org/libraries/)

# Aspire integrations for Chroma

The Chroma integrations for Aspire are part of the Aspire Community Toolkit, merged with [CommunityToolkit/Aspire#2219](https://github.com/CommunityToolkit/Aspire/pull/2219). They are on NuGet as CommunityToolkit.Aspire.Hosting.Chroma and CommunityToolkit.Aspire.Chroma. They started here as ChromaDotNet.Aspire.

  * Latest release **17.0.0**
  * [NuGet (hosting)](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Chroma)
  * [NuGet (client)](https://www.nuget.org/packages/CommunityToolkit.Aspire.Chroma)
  * [GitHub](https://github.com/CommunityToolkit/Aspire/tree/main/src/CommunityToolkit.Aspire.Chroma)
  * [Documentation](https://github.com/CommunityToolkit/Aspire/tree/main/src/CommunityToolkit.Aspire.Chroma#readme)
  * [Aspire Community Toolkit](https://github.com/CommunityToolkit/Aspire)

## What they do

  * [CommunityToolkit.Aspire.Hosting.Chroma](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Chroma): for the AppHost: `AddChroma`, `WithDataVolume`, `WithDataBindMount`. Image `chromadb/chroma:1.5.9`, health check on `/api/v2/heartbeat`. It needs Aspire 17.
  * [CommunityToolkit.Aspire.Chroma](https://www.nuget.org/packages/CommunityToolkit.Aspire.Chroma): for a service: `AddChromaClient`, `AddKeyedChromaClient`, with ChromaDotNet.Client, a health check, traces and metrics. It connects to a Chroma server or to distributed Chroma, the one Chroma Cloud runs on: on Chroma Cloud, or installed elsewhere with `Distributed=true` in the connection string.

[ChromaDotNet.Aspire.Hosting](https://www.nuget.org/packages/ChromaDotNet.Aspire.Hosting) is deprecated: it moved to CommunityToolkit.Aspire.Hosting.Chroma. An AppHost on Aspire 13 can keep using its 0.2.10, with the same `AddChroma`, `WithDataVolume` and `WithDataBindMount`: CommunityToolkit.Aspire.Hosting.Chroma needs Aspire 17.

## Install

In the service:

`dotnet add package CommunityToolkit.Aspire.Chroma`

In the AppHost, on Aspire 17:

`dotnet add package CommunityToolkit.Aspire.Hosting.Chroma`

## Example

Add Chroma to the AppHost, and the client to the service that uses it. As in the templates of Aspire 17, the AppHost adds the service with `AddDotnetProject` and the path of its project file:

AppHost and service
    
    
    // AppHost
    var chroma = builder.AddChroma("chroma").WithDataVolume();
    builder.AddDotnetProject("api", "../ApiService/ApiService.csproj")
        .WithReference(chroma)
        .WaitFor(chroma);
    
    // Service
    builder.AddChromaClient("chroma");

Tested on 7 December 2026: the AppHost code builds with CommunityToolkit.Aspire.Hosting.Chroma 17.0.0 on Aspire 17.0.1, and the service code connects to Chroma 1.5.9 with CommunityToolkit.Aspire.Chroma 17.0.0.
