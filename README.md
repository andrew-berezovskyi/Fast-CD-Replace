# FastCdReplace

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

FastCdReplace is a Windows Forms tool for applying the project's CD rules to blocks of positive integers. It reads plain text and can write both a readable result and a binary result for [FastDcReplace](https://github.com/andrew-berezovskyi/Fast-DC-Replace).

## Run on Windows

Install the .NET 8 SDK and run from the repository root:

```powershell
dotnet run --project FastCdReplace/FastCdReplace.csproj
```

For IDE use, open [FastCdReplace.slnx](FastCdReplace.slnx) in a Visual Studio version with `.slnx` support and the .NET desktop development workload.

## Process a file

1. Create an input folder such as `CD-in` and place one or two `.txt` files directly inside it. The app does not search subfolders.
2. Start the app, select that folder, and start processing. Enable parallel processing to handle two files concurrently.
3. By default, inspect `CD-out` beside the input folder. Each input produces `<name>-CDout.txt` and `<name>-CDout.bin`. Disable output creation if you only want processing progress and optional statistics.

Each block begins with its value count, followed by that many positive integers. Whitespace separates the numbers. For example, this block contains three values:

```text
3
2
4
1
```

The text result uses the same count-and-values layout. Binary blocks store a 24-bit value count followed by unary-coded values. Use the companion app to read either output format.

## How it works

| Source | Responsibility |
| --- | --- |
| [MainForm.cs](FastCdReplace/Forms/MainForm.cs) | Folder selection, processing options, progress, and statistics |
| [CdAlgorithmProcessor.cs](FastCdReplace/Core/CdAlgorithmProcessor.cs) | Text input, per-block processing, and output writing |
| [CdTextTransformer.cs](FastCdReplace/Core/CdTextTransformer.cs) | CD transformation rules |

This educational utility implements a project-specific format for integer blocks. There is no automated test project in this repository. To inspect both output paths manually, run the sample above, open the resulting `CD-out` folder in FastDcReplace, and compare the two reconstructed sequences with the input values.

## License

The original application code and accompanying documentation are available under the [MIT License](LICENSE).
