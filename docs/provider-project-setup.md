# Project Setup and the Model

**Stage 2 of the provider authoring journey**

## Project Setup

### Create the Provider Project

Copy the template to get started:

```bash
# Navigate to your repository
cd your-provider-repo

# Copy the template and rename to YOUR organisation's prefix
# (Vouchfx.Community.* is reserved for providers hosted in the hub's
#  community/ directory — external providers use <Org>.Steps.<Name>)
cp -r template/Vouchfx.Community.Hello src/YourOrg.Steps.YourKind
cd src/YourOrg.Steps.YourKind

# Rename the namespace (via find/replace in your IDE)
# Vouchfx.Community.Hello → YourOrg.Steps.YourKind
```

### The `.csproj` File

Your provider project must:
- Reference `Vouchfx.Sdk` (use the published SDK version selected in `Directory.Build.props`) and no `Vouchfx.Engine.*` package. Add a third-party package only when your emitted code needs one: `Vouchfx.Community.JsonRpc` also references `JsonPath.Net`, and pairs it with `ICompileReferenceContributor` (see [the contract guide](provider-contract.md))
- Use a **non-reserved namespace** (never `Vouchfx.Engine.*` or `Vouchfx.Steps.*`)
- Target `net8.0`. It is the v1 provider contract target: the engine's `vouchfx providers install`
  installs only `net8.0`-compatible assets (the hub requires exactly `lib/net8.0`), and
  `Vouchfx.Sdk` is `net8.0`. It is a build target, not a runtime
  requirement, so do not raise it. Build with the .NET 10 SDK. Providers run inside the
  published `vouchfx` CLI. Releases from 1.4.0, and a CLI built from current engine source,
  target `net10.0` (`RollForward` is `Major` on that source). They need a .NET 10 runtime, or
  a newer major runtime when .NET 10 is absent, and they do not start on .NET 8 or 9. Install
  the current stable tool with `dotnet tool install --global vouchfx`, with no roll-forward
  flag. Releases through 1.2.1 target .NET 8; on a machine that has .NET 10 and not .NET 8,
  that older tool is the one that needs
  `dotnet tool install --global vouchfx --version 1.2.1 --allow-roll-forward` (or
  `DOTNET_ROLL_FORWARD=Major` for the command). `dotnet tool update` has no
  `--allow-roll-forward`, so to change version uninstall the tool, then install it again.
  Your test project should target `net10.0` (the hub's test projects do, without roll-forward)
  and can still reference the `net8.0` provider library and `Vouchfx.Sdk.Testing`.

The example targets the published Vouchfx.Sdk 1.2.0 package. Its supporting SDK
closure packages are also published on NuGet.org, so public consumers can restore this
exact version.

Here is the minimal structure:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <RootNamespace>YourOrg.Steps.YourKind</RootNamespace>
    <LangVersion>12.0</LangVersion>
  </PropertyGroup>

  <ItemGroup>
    <!-- Frozen v1 SDK contract — no engine dependencies needed.
         Published SDK release 1.2.0; see the project guide above. -->
    <PackageReference Include="Vouchfx.Sdk" Version="1.2.0" />
  </ItemGroup>

</Project>
```

Restore the SDK from NuGet.org at the pinned version, whose dependency closure is publicly available (see `CONTRIBUTING.md` "Building against the SDK"). For advanced use cases testing against the engine's unreleased `main` branch, see the "Building against engine main (optional)" subsection in `CONTRIBUTING.md`.

### Assembly-Graph Hygiene

The engine refuses provider DLLs that declare the reserved namespaces at startup:

- `Vouchfx.Engine.*` — reserved for engine internals
- `Vouchfx.Steps.*` — reserved for Core providers

Use your own namespace: `MyOrg.Steps.Kafka` or `Example.Steps.Hello` for externally hosted providers (the `<Org>.Steps.<Name>` convention); `Vouchfx.Community.<Name>` is the convention reserved for providers hosted in this hub's `community/` directory. This prevents collisions when multiple providers are loaded together.

**Why this matters:** Your provider DLL is loaded into the host process alongside others. If two providers both declare `Vouchfx.Steps.Foo`, the assembly-graph loader sees a collision and refuses the suite. Using a unique namespace keeps the host assembly graph clean.

### Build Warnings

This hub's root `Directory.Build.props` sets `TreatWarningsAsErrors` for every project. In your own repository, request the same strictness explicitly:

```bash
dotnet build your-provider.csproj /p:TreatWarningsAsErrors=true
```

Your provider must build with **zero warnings**. The conformance workflow enforces this for all hub submissions.

### AWS SDK assemblies

If the provider references the AWS SDK, ship the same assembly versions as the engine
release it loads into. Two versions of one assembly name are refused before any step runs:
`AssemblyGraphGuard` throws `AssemblyVersionConflictException` when the closure contains
more than one version of the same simple name.

| Engine | `AWSSDK.DynamoDBv2` | `AWSSDK.S3` | `AWSSDK.Core` |
| --- | --- | --- | --- |
| Stable `v1.4.0` (`Directory.Packages.props` on that tag) | 3.7.513.4 | 3.7.511.8 | not centrally pinned on that tag |
| Pre-release `v1.5.0-rc.1`, and current engine source | 4.1.0.3 | 4.1.2 | 4.1.1.2, pinned beside the other two |

`v1.4.0` is the newest stable GitHub release (published 2026-11-21). As of 2026-11-29,
`v1.5.0` is a section in the engine changelog and not a published GitHub release. The
engine changelog entry for `1.5.0-rc.1` records what the move to AWSSDK 4 changes for a
provider and for `script.csharp` steps that call the SDK. `v1.4.0` does not include that
move.

## The Model — Strongly-Typed Step Shape

Your step model is an immutable `record` implementing `IStepModel`. It represents the YAML shape the test author writes.

### Example: JsonRpc Model

From the first community provider, `Vouchfx.Community.JsonRpc`:

```csharp
using Vouchfx.Sdk;

namespace Vouchfx.Community.JsonRpc;

/// <summary>
/// A single JSONPath assertion evaluated against the JSON-RPC response envelope's result.
/// </summary>
public sealed record JsonRpcResultAssertion(string Path, string ExpectedJson);

/// <summary>
/// The optional expect block for an rpc.json-rpc step.
/// Either Result (a list of JSONPath assertions) or ErrorCode (a negative test), never both.
/// </summary>
public sealed record JsonRpcExpect(
    IReadOnlyList<JsonRpcResultAssertion>? Result = null,
    int? ErrorCode = null);

/// <summary>
/// Strongly-typed model for the rpc.json-rpc step kind (JSON-RPC 2.0 over HTTP).
/// </summary>
public sealed record JsonRpcModel(
    string Url,
    string Method,
    string? ParamsJson,
    bool Notification,
    JsonRpcExpect? Expect) : IStepModel;
```

This maps to YAML like:

```yaml
- id: call-sum
  type: rpc.json-rpc
  url: "http://localhost:8080/rpc"
  method: sum
  params:
    a: 2
    b: 3
  expect:
    result:
      - path: "$.sum"
        value: 5
  capture:
    total: "$.result.sum"
```

### Rules

1. **Never use `Dictionary<string,object>`** — always a record. The engine enforces this; loosely-typed dictionaries defeat compile-time checking and make validation harder.
2. **Properties are immutable.** Use `record` syntax, not mutable `class`.
3. **One property per YAML field** the author writes (plus the engine's universal fields: `capture`, `verifyMode`, `timeout`, `continueOnFailure`).
4. **Nested structures are nested records.** In the example above, `JsonRpcExpect` and `JsonRpcResultAssertion` are records, not dictionaries.
5. **Strings for template-resolved values.** Fields that support `{placeholder}` or `${secret:source/path}` substitution are strings; their resolution happens at step-execution time, not bind time.

---

**Next:** [The Contract Surfaces](provider-contract.md) — the four mandatory interfaces and three optional extension interfaces your provider implements.
