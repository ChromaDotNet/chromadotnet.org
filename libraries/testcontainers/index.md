Source: https://chromadotnet.org/libraries/testcontainers/

[Libraries](https://chromadotnet.org/libraries/)

# ChromaDotNet.Testcontainers

Moved to [Testcontainers.Chroma](https://www.nuget.org/packages/Testcontainers.Chroma), in [Testcontainers for .NET](https://github.com/testcontainers/testcontainers-dotnet). ChromaDotNet.Testcontainers is deprecated and its repository is archived. Testcontainers.Chroma starts a throwaway Chroma container in your tests. The container is ready when the Chroma API answers its heartbeat, so the module works with any Chroma image, whatever its tag.

  * Moved to **Testcontainers.Chroma**
  * [NuGet](https://www.nuget.org/packages/Testcontainers.Chroma)
  * [GitHub](https://github.com/testcontainers/testcontainers-dotnet/tree/develop/src/Testcontainers.Chroma)
  * [Module page](https://dotnet.testcontainers.org/modules/chroma/)
  * [Testcontainers.com](https://testcontainers.com/modules/chroma/)
  * [Archived repository](https://github.com/ChromaDotNet/ChromaDB.Testcontainers)

## Install

`dotnet add package Testcontainers.Chroma`

The example also uses the client:

`dotnet add package ChromaDotNet.Client`

## Example

Start Chroma in a container and connect ChromaDotNet.Client to it. Docker must be running.

Program.cs
    
    
    using ChromaDB.Client;
    using Testcontainers.Chroma;
    
    await using var chroma = new ChromaBuilder("chromadb/chroma:1.5.9").Build();
    await chroma.StartAsync();
    
    using var client = new ChromaClient(chroma.GetConnectionString());
    var collection = await client.CreateCollectionAsync("documents");
    Console.WriteLine($"{collection.Name} on {chroma.GetConnectionString()}");

Tested on 7 December 2026 with Testcontainers.Chroma 4.17.0 and ChromaDotNet.Client 2.23.1.

## Moving

Change the package reference:

`dotnet remove package ChromaDotNet.Testcontainers`

`dotnet add package Testcontainers.Chroma`

The namespace stays `Testcontainers.Chroma`. From 0.2.0 the API is the same. Testcontainers.Chroma needs Testcontainers 4.17.0 or later. The [module page](https://dotnet.testcontainers.org/modules/chroma/) shows how to use it.

From 0.1.x, pass the image to the constructor, for example `new ChromaBuilder("chromadb/chroma:1.5.9")`, in place of `new ChromaBuilder()` or `ChromaBuilder.ChromaImage`. Use `ChromaBuilder.ChromaPort` in place of `ChromaBuilder.ChromaHttpPort`.

## History

A [Testcontainers for .NET](https://dotnet.testcontainers.org/) module for [Chroma](https://www.trychroma.com/), published as `ChromaDotNet.Testcontainers` from 0.1.0 to 0.2.0. It started as a copy of the Qdrant module of Testcontainers for .NET, under the MIT license. Testcontainers for .NET accepted it in [testcontainers/testcontainers-dotnet#1784](https://github.com/testcontainers/testcontainers-dotnet/pull/1784) and ships it from 4.17.0.
