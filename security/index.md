Source: https://chromadotnet.org/security/

# Security

This page is about `ChromaDotNet.Client` and `ChromaDotNet.Client.DependencyInjection`, the packages the other ChromaDotNet libraries build on. The full policy is in [SECURITY.md](https://github.com/ChromaDotNet/ChromaDB.Client/blob/main/SECURITY.md).

## How the packages are published

  * Only the CI publishes the packages, from the version tags of [ChromaDotNet/ChromaDB.Client](https://github.com/ChromaDotNet/ChromaDB.Client), with [NuGet trusted publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing). No person and no repository keeps a NuGet API key.
  * The `ChromaDotNet.*` prefix is reserved on nuget.org for this organization.
  * The organization requires two-factor authentication.

## What every change goes through

  * `main` takes changes only through pull requests, and only when these checks pass: the tests on nine Chroma versions from 0.4.10 to 1.5.9, the trimming and NativeAOT build, the .NET Framework build, and CodeQL. The rule has no exceptions.
  * The workflows pin their actions to commit hashes.
  * Dependabot watches the dependencies and the actions, and [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/ChromaDotNet/ChromaDB.Client) rates the repository.

## What the packages depend on

  * `ChromaDotNet.Client`: System.Text.Json, System.Diagnostics.DiagnosticSource, System.Memory and Microsoft.Extensions.AI.Abstractions, all from Microsoft.
  * `ChromaDotNet.Client.DependencyInjection`: the client, Microsoft.Extensions.DependencyInjection.Abstractions and Microsoft.Extensions.Http.

## Security fixes

  * [2.24.1](https://github.com/ChromaDotNet/ChromaDB.Client/releases/tag/v2.24.1), 14 December 2026: on .NET Framework, `ChromaDotNet.Client` brings System.Text.Json 10.0.16 in place of 10.0.12, which is in the affected range of [CVE-2026-128145](https://github.com/advisories/GHSA-jhxf-6qff-p2jg) and [CVE-2026-136570](https://github.com/advisories/GHSA-mr7c-36pq-2g89). The .NET Standard 2.0 build keeps System.Text.Json 8.0.6, outside the affected ranges. The .NET 10 build uses the System.Text.Json of the runtime, which the .NET runtime 10.0.16 fixes.

## Verifying a package

The latest [GitHub release](https://github.com/ChromaDotNet/ChromaDB.Client/releases/latest) has the packages that the CI built from the version tag, with their Sigstore signatures and their build provenance. nuget.org serves the same packages with its repository signature added. So the two files have different hashes, and each check works on one of them.

On the package from the GitHub release, with Cosign 3 or later:
    
    
    cosign verify-blob ChromaDotNet.Client.2.24.1.nupkg --bundle ChromaDotNet.Client.2.24.1.nupkg.sigstore.json --certificate-identity-regexp '^https://github[.]com/ChromaDotNet/ChromaDB[.]Client/[.]github/workflows/release-assets[.]yml@' --certificate-oidc-issuer https://token.actions.githubusercontent.com
    

On the package from the GitHub release, with the GitHub CLI:
    
    
    gh attestation verify ChromaDotNet.Client.2.24.1.nupkg --bundle provenance-v2.24.1.intoto.jsonl --repo ChromaDotNet/ChromaDB.Client --signer-workflow ChromaDotNet/ChromaDB.Client/.github/workflows/ci.yml --source-ref refs/tags/v2.24.1
    

On the package from nuget.org:
    
    
    dotnet nuget verify --all ChromaDotNet.Client.2.24.1.nupkg
    

## Reporting a vulnerability

Do not report a vulnerability in a public issue. Report it privately on GitHub: [Report a vulnerability](https://github.com/ChromaDotNet/ChromaDB.Client/security/advisories/new). We acknowledge the report within 7 days, and confirm or rule it out within 14 days. Security fixes go into the latest release.
