# DiscreteMathCalculator - Windows Source Code

DiscreteMathCalculator is an interactive graphical application for exploring discrete mathematics, number theory, combinatorics, graph theory, elliptic curves and cryptography.

This repository contains the complete application source code, supporting application sources and bundled third-party library sources for building on Windows 11 x64.

## System Requirements

- Windows 11 x64
- MSYS2 UCRT64 development environment
- GCC and G++
- Ninja
- CMake (tested with version 4.5.1)

## Installing the Development Tools

Install MSYS2 from https://www.msys2.org/ using the default installation directory C:\msys64.

Open the MSYS2 terminal and update the system:

```bash
pacman -Syu
```

Restart the MSYS2 terminal if requested and repeat the update command.

Install the required development tools:

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-ninja gcc make m4 perl
```

Install CMake from https://cmake.org/download/ and add it to the Windows PATH.

No separately installed third-party mathematical or graphical libraries are required.

## Building from Source

Open PowerShell and change to the directory containing the downloaded source code.

### 1. Configure

```powershell
$env:Path = "C:\msys64\ucrt64\bin;$env:Path"
cmake -S . -B Windows-ReleaseBuild -G Ninja "-DCMAKE_BUILD_TYPE=Release" "-DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe" "-DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe" "-DCMAKE_MAKE_PROGRAM=C:/msys64/ucrt64/bin/ninja.exe" "-DCMAKE_POLICY_VERSION_MINIMUM=3.5"
```

### 2. Build

```powershell
cmake --build Windows-ReleaseBuild --target DiscreteMathCalculator --parallel 8
```

The initial build may take considerable time because all supporting libraries and applications are compiled from source.

### 3. Run

```powershell
Start-Process ".\Windows-ReleaseBuild\DiscreteMathCalculator.exe" -WorkingDirectory ".\Windows-ReleaseBuild"
```

### 4. Remove All Build Products

Close the application and its supporting programs before executing:

```powershell
Remove-Item ".\Windows-ReleaseBuild" -Recurse -Force
```

## Bundled Third-Party Libraries

- wxWidgets 3.2.2.1
- wxShapeFramework
- LEMON
- VFLib
- nauty
- GMP and GMPXX
- NTL
- MIRACL
- Crypto++
- OGDF and COIN

All these libraries are integrated into the main CMake build.

## Additional Programs

The project includes demonstration programs and utilities for digital signatures, Diffie-Hellman key exchange, elliptic curves, quadratic sieves and other algorithms.

These programs are automatically built by the main CMake configuration.

## Build Status

The Windows Release configuration has been successfully compiled using CMake, Ninja and MSYS2 UCRT64 GCC.

An independent source directory has also been successfully configured and compiled.

Building on a different Windows computer has not yet been verified.

## Documentation

[DiscreteMathCalculator User Documentation (PDF)](https://github.com/williamford35/DiscreteMathCalculator-Windows/blob/main/DiscreteMathCalculator.pdf)

## DiscreteMathCalculator Distributions

- [Windows 11 x64 Application](https://github.com/williamford35/DiscreteMathCalculator-Windows)
- [macOS Apple Silicon Application](https://github.com/williamford35/DiscreteMathCalculator-macOS)
- [macOS Apple Silicon Source Code](https://github.com/williamford35/DiscreteMathCalculator-Source)
- [Windows x64 Source Code](https://github.com/williamford35/DiscreteMathCalculator-Windows-Source)

## License

See LICENSE for project licensing information.

Bundled third-party libraries retain their respective licenses.

## All DiscreteMathCalculator Distributions

| Platform | Compiled Application | Source Code |
|---|---|---|
| macOS ARM64 | [Download](https://github.com/williamford35/DiscreteMathCalculator-macOS) | [Source](https://github.com/williamford35/DiscreteMathCalculator-macOS-Source) |
| Windows x86-64 | [Download](https://github.com/williamford35/DiscreteMathCalculator-Windows) | [Source](https://github.com/williamford35/DiscreteMathCalculator-Windows-Source) |
| Linux x86-64 | [Download](https://github.com/williamford35/DiscreteMathCalculator-Linux-x64) | [Source](https://github.com/williamford35/DiscreteMathCalculator-Linux-x64-Source) |
