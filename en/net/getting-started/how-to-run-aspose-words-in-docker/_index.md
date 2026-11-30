---
title: How to Run Aspose.Words in Docker
second_title: Aspose.Words for .NET
articleTitle: How to Run Aspose.Words in Docker
linktitle: How to Run Aspose.Words in Docker
type: docs
description: "Build and run an Aspose.Words for .NET document converter in Linux, Alpine, or Windows Nano Server Docker containers using matching SkiaSharp native assets."
weight: 120
ai_search_scope: words_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
ai_search_fast_endpoint: "https://docsearch.api.aspose.cloud/search"
url: /net/how-to-run-aspose-words-in-docker/
timestamp: 2026-11-27-14-24-11
---

{{% alert color="grey" %}}

## Purpose Summary

Run an Aspose.Words for .NET console application in Docker to convert a document to PDF. This article provides examples for Ubuntu Linux, Alpine Linux, and Windows Nano Server with the required native dependencies.

{{% /alert %}}

Aspose.Words can create, modify, and render documents inside a container without requiring Microsoft Word to be installed. The examples use .NET 10, Aspose.Words 26.11.0, and x64 containers. The application uses the default save options and accepts paths as arguments, so the same code works on Linux and Windows.

## Prerequisites

- Install [Docker Desktop](https://docs.docker.com/desktop/) or Docker Engine for your platform.
- Install the [.NET 10 SDK](https://learn.microsoft.com/en-us/dotnet/core/install/) to create the project.
- Prepare an input document. The Windows host examples use `C:\Temp\in.docx`.
- For licensed conversion, prepare a valid Aspose.Words license. The examples use `C:\Temp\Aspose.Words.NET.lic`. If no license is supplied, Aspose.Words runs in evaluation mode and applies the corresponding evaluation restrictions.

Docker Desktop on Windows runs either Linux or Windows containers. Select the mode that matches the Dockerfile before building or running the container. Nano Server requires a Windows host with compatible container support; use Hyper-V isolation when supported and required for host/container version compatibility.

## Select SkiaSharp Native Assets

Modern .NET and .NET Standard builds of Aspose.Words use SkiaSharp for graphics. The managed SkiaSharp dependency is restored with Aspose.Words, but Linux and Nano Server require additional platform-specific native assets to be added to the **application project**.

**Match the version of every `SkiaSharp.NativeAssets.*` package to the resolved SkiaSharp NuGet package version used by Aspose.Words**. Do not install the latest native-assets version independently. After adding or updating Aspose.Words, inspect the dependency tree:

```powershell
dotnet list package --include-transitive
```

Check `SkiaSharp` in the output, or inspect the dependency group for your target framework on [Aspose.Words on NuGet](https://www.nuget.org/packages/Aspose.Words). Use the NuGet **package version**, not the assembly version reported at runtime.

The following version ranges show when the SkiaSharp dependency changed, as verified against NuGet metadata through Aspose.Words 26.11.0:

| Aspose.Words version range | Target framework | SkiaSharp dependency / matching native-assets version |
| --- | --- | --- |
| >= [26.10.0](https://www.nuget.org/packages/Aspose.Words/26.10.0) | .NET / .NET Standard 2.0 | 4.152.1 |
| >= [25.6.0](https://www.nuget.org/packages/Aspose.Words/25.7.0), < 26.10.0 | .NET / .NET Standard 2.0 | 3.119.0 |
| >= [25.2.0](https://www.nuget.org/packages/Aspose.Words/25.2.0), < 25.6.0 | .NET / .NET Standard 2.0 | 3.116.1 |

NuGet specifies these as minimum dependency versions. Match native assets to the actual resolved SkiaSharp version and recheck newer Aspose.Words releases.

Always recheck the resolved version if other dependencies reference SkiaSharp as well.

### Linux: Standard or NoDependencies?

Choose **one** of these Linux packages:

| Package | Requirements and use |
| --- | --- |
| [SkiaSharp.NativeAssets.Linux](https://www.nuget.org/packages/SkiaSharp.NativeAssets.Linux) | Requires fontconfig: install `libfontconfig1` on Ubuntu/Debian or `fontconfig` on Alpine. |
| [SkiaSharp.NativeAssets.Linux.NoDependencies](https://www.nuget.org/packages/SkiaSharp.NativeAssets.Linux.NoDependencies) | Does not require fontconfig. Use this package if you cannot or prefer not to install fontconfig. |

For the standard package on Ubuntu/Debian, install fontconfig **inside the runtime image**, not just on the host or in the build stage:

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends libfontconfig1 \
    && rm -rf /var/lib/apt/lists/*
```

For Ubuntu/Debian x64, publish with `linux-x64`. For Alpine x64, use `linux-musl-x64`.

### Windows Nano Server

Add [SkiaSharp.NativeAssets.NanoServer](https://www.nuget.org/packages/SkiaSharp.NativeAssets.NanoServer) with the matching SkiaSharp version. Its x64 native DLL avoids the `CreateFontPackage` dependency on `FONTSUB.dll`, which is unavailable in Nano Server.

See the [SkiaSharp package guide](https://github.com/mono/SkiaSharp/blob/main/documentation/dev/packages.md#platform-packages) for platform details.

## Create the Conversion Application

The following commands work in PowerShell or a shell with the .NET SDK available:

```powershell
dotnet new console --framework net10.0 --name WordsDocker
cd WordsDocker
dotnet add package Aspose.Words --version 26.11.0
dotnet add package SkiaSharp.NativeAssets.Linux --version 4.152.1
dotnet add package SkiaSharp.NativeAssets.NanoServer --version 4.152.1
```

This shared project can be published for either OS, as .NET selects the appropriate native assets for the target runtime. For a Linux-only or Nano Server-only application, add only the native-assets package for that platform.

To use the Linux `NoDependencies` variant instead, replace the Linux package:

```powershell
dotnet remove package SkiaSharp.NativeAssets.Linux
dotnet add package SkiaSharp.NativeAssets.Linux.NoDependencies --version 4.152.1
```

Replace `Program.cs` with:

```csharp
using Aspose.Words;
using Aspose.Words.Fonts;
using Aspose.Words.Loading;

// Supply container paths for the input, output, optional license, and fonts.
if (args.Length < 2 || args.Length > 4)
{
    Console.Error.WriteLine(
        "Usage: WordsDocker <input> <output> [license-or-dash] [fonts-directory]");
    return 1;
}

try
{
    // Apply the license before loading the document.
    if (args.Length >= 3 && args[2] != "-")
    {
        License license = new License();
        license.SetLicense(args[2]);
    }
    else
        Console.WriteLine("Evaluation mode: no license supplied.");

    // Configure the font folder globally before loading any documents.
    if (args.Length == 4)
    {
        if (!Directory.Exists(args[3]))
            throw new DirectoryNotFoundException(args[3]);
        FontSettings.DefaultInstance.SetFontsFolder(args[3], true);
    }

    LoadOptions loadOptions = new LoadOptions { WarningCallback = new ConversionWarnings() };
    Document document = new Document(args[0], loadOptions);

    // The output extension selects the format; use default save options.
    string output = Path.GetFullPath(args[1]);
    Directory.CreateDirectory(Path.GetDirectoryName(output)!);
    document.Save(output);
    Console.WriteLine($"Saved: {output}");
    return 0;
}
catch (Exception exception)
{
    // Return a failure exit code to Docker.
    Console.Error.WriteLine(exception);
    return 1;
}

sealed class ConversionWarnings : IWarningCallback
{
    public void Warning(WarningInfo info)
    {
        Console.Error.WriteLine($"Warning [{info.WarningType}]: {info.Description}");
    }
}
```

The optional fourth argument configures a fonts folder through `FontSettings.DefaultInstance`, which is used globally by documents without their own font settings. This replaces the default font sources, so the specified folder should contain all fonts required by the document. Mount that folder into the container and pass its container path. Use `-` for the license argument when supplying fonts without a license.

Containers might not include the fonts used by your document. Aspose.Words substitutes missing fonts, which can change the layout. Supply the required fonts when rendering fidelity matters.

The output extension selects the save format: for example, `.pdf`, `.docx`, or `.png`. By default, saving a document as PNG renders only the first page. Use `SaveOptions` when you need format-specific settings.

Conversion failures return a nonzero exit code; loading and saving warnings are written to standard error.

Create a `.dockerignore` beside `WordsDocker.csproj`:

```text
**
!WordsDocker.csproj
!Program.cs
!Dockerfile*
```

This prevents input documents, license files, and build outputs from being included in the image.

## Build a Linux Image

Switch Docker Desktop to **Linux containers**. Create `Dockerfile.linux` beside `WordsDocker.csproj`:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0-noble AS build
WORKDIR /src
COPY WordsDocker.csproj .
RUN dotnet restore -r linux-x64
COPY Program.cs .
RUN dotnet publish -c Release -r linux-x64 --self-contained false --no-restore -o /publish

FROM mcr.microsoft.com/dotnet/runtime:10.0-noble
RUN apt-get update && apt-get install -y --no-install-recommends \
    libfontconfig1 fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=build /publish .
ENTRYPOINT ["dotnet", "WordsDocker.dll"]
```

The `noble` images use Ubuntu 24.04. The runtime stage installs the fontconfig dependency required by `SkiaSharp.NativeAssets.Linux` and includes DejaVu fonts.

If you use `SkiaSharp.NativeAssets.Linux.NoDependencies`, remove `libfontconfig1` from the installation command.

### Run from a Windows Host (PowerShell)

Place `in.docx` and, if applicable, `Aspose.Words.NET.lic` in `C:\Temp`. Create a separate output directory:

```powershell
New-Item -ItemType Directory -Path C:\Temp\words_output -Force
docker build --pull -f Dockerfile.linux -t words-linux .
docker run --rm `
  --mount "type=bind,source=C:\Temp,target=/input,readonly" `
  --mount "type=bind,source=C:\Temp\words_output,target=/output" `
  words-linux /input/in.docx /output/out_linux.pdf /input/Aspose.Words.NET.lic
```

The output is `C:\Temp\words_output\out_linux.pdf`. To run without a license, omit the last application argument. Any existing file at the specified output path is overwritten.

### Run from a Linux Host (Bash)

Prepare `in.docx` and the license in an `input` directory beside the project:

```bash
mkdir -p output
docker build --pull -f Dockerfile.linux -t words-linux .
docker run --rm \
  --mount "type=bind,source=$(pwd)/input,target=/input,readonly" \
  --mount "type=bind,source=$(pwd)/output,target=/output" \
  words-linux /input/in.docx /output/out_linux.pdf /input/Aspose.Words.NET.lic
```

Linux container paths are case-sensitive. Bind-mount source directories must exist before running Docker.

## Build an Alpine Linux Image

Use the same application and Linux native-assets package. Create `Dockerfile.alpine`:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine3.24 AS build
WORKDIR /src
COPY WordsDocker.csproj .
RUN dotnet restore -r linux-musl-x64
COPY Program.cs .
RUN dotnet publish -c Release -r linux-musl-x64 --self-contained false --no-restore -o /publish

FROM mcr.microsoft.com/dotnet/runtime:10.0-alpine3.24
RUN apk add --no-cache fontconfig freetype libstdc++ icu-libs icu-data-full ttf-dejavu
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false
WORKDIR /app
COPY --from=build /publish .
ENTRYPOINT ["dotnet", "WordsDocker.dll"]
```

Build with `docker build --pull -f Dockerfile.alpine -t words-alpine .`. Use the Linux run commands above, replacing `words-linux` with `words-alpine` and the output name with `out_alpine.pdf`.

Use `linux-musl-x64` for Alpine. When using `Linux.NoDependencies`, you can remove the explicit `fontconfig` package from the installation command, but `ttf-dejavu` still installs it as a dependency. If fontconfig must be avoided, provide fonts without installing `ttf-dejavu` instead.

## Build a Windows Nano Server Image

Switch Docker Desktop to **Windows containers**. Create `Dockerfile.windows`:

```dockerfile
# escape=`
FROM mcr.microsoft.com/dotnet/sdk:10.0-windowsservercore-ltsc2022 AS build
SHELL ["cmd", "/S", "/C"]
WORKDIR C:\src
COPY WordsDocker.csproj .
RUN dotnet restore -p:RuntimeIdentifier=win-x64
COPY Program.cs .
RUN dotnet publish -c Release -p:RuntimeIdentifier=win-x64 --self-contained false --no-restore -o C:\publish

FROM mcr.microsoft.com/dotnet/runtime:10.0-nanoserver-ltsc2022
USER ContainerAdministrator
WORKDIR C:\app
COPY --from=build C:\publish .
ENTRYPOINT ["dotnet", "WordsDocker.dll"]
```

The Server Core SDK image is used to build the application, while the final image runs it on Nano Server. Both images use LTSC 2022. When changing versions, ensure that the SDK, runtime, and Windows release tags are compatible with each other. Keep the `SkiaSharp.NativeAssets.NanoServer` reference in the application project.

### Build and Run (PowerShell)

Run the following commands on a Windows host that supports Hyper-V isolation:

```powershell
New-Item -ItemType Directory -Path C:\Temp\nano_output -Force
docker build --pull --isolation hyperv -f Dockerfile.windows -t words-nano .
docker run --rm --isolation hyperv `
  --mount "type=bind,source=C:\Temp,target=C:\input,readonly" `
  --mount "type=bind,source=C:\Temp\nano_output,target=C:\output" `
  words-nano C:\input\in.docx C:\output\out_nanoserver.pdf C:\input\Aspose.Words.NET.lic
```

The output is `C:\Temp\nano_output\out_nanoserver.pdf`. Use process isolation only when your host/container versions are compatible with it. See [Windows container version compatibility](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility).

## Enable OpenType Features with HarfBuzz

To enable [OpenType features with HarfBuzz](https://docs.aspose.com/words/net/enable-opentype-features/) in the Linux images above, install the native HarfBuzz library in the Dockerfile's **runtime stage**:

```dockerfile
# Ubuntu: add this instruction to Dockerfile.linux after the runtime FROM instruction
RUN apt-get update && apt-get install -y --no-install-recommends libharfbuzz-dev \
    && rm -rf /var/lib/apt/lists/*
```

```dockerfile
# Alpine: add this instruction to Dockerfile.alpine after the runtime FROM instruction
RUN apk add --no-cache harfbuzz-dev
```

Rebuild the Docker image after adding the package.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Docker reports an OS/platform mismatch | Switch to the matching Linux or Windows container engine. |
| `DllNotFoundException` for `libSkiaSharp` | Add the correct native-assets package, ensure that its version matches the resolved SkiaSharp version, and publish for the correct architecture and runtime identifier (RID). |
| Missing `libfontconfig.so.1` | Install fontconfig in the Linux runtime image, or select `Linux.NoDependencies`. |
| Nano Server crashes during graphics/rendering | Confirm that the published `libSkiaSharp.dll` comes from the NanoServer package matching your SkiaSharp version. Publish to a clean directory to avoid stale native DLLs. |
| Windows container fails to start | Check host/build compatibility and the supported isolation mode. |
| License/input/output cannot be accessed | Use container paths in application arguments and verify the permissions for the host directories used in bind mounts. |

## FAQ

1. **How do I apply a license in Docker?**  
   Mount the folder containing the license file as read-only and pass the container path to `License.SetLicense`, as shown above.

2. **Which save formats work in containers?**  
   Aspose.Words supports PDF, DOCX, HTML, XPS, SVG, raster images, and other `SaveFormat` outputs. Test the formats you need with the appropriate native assets on your target image.

## See Also

- [Official .NET container images](https://github.com/dotnet/dotnet-docker)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [SkiaSharp native-assets and container guidance](https://github.com/mono/SkiaSharp/blob/main/documentation/dev/packages.md)
- [SkiaSharp.NativeAssets.Linux](https://www.nuget.org/packages/SkiaSharp.NativeAssets.Linux)
- [SkiaSharp.NativeAssets.Linux.NoDependencies](https://www.nuget.org/packages/SkiaSharp.NativeAssets.Linux.NoDependencies)
- [SkiaSharp.NativeAssets.NanoServer](https://www.nuget.org/packages/SkiaSharp.NativeAssets.NanoServer)
