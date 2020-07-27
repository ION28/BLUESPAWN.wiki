# Setting up your Development Environment

## Environment Requirements

You _may_ be able to get this to run on different OSs / environments, but we strongly recommend using the below

* Windows 10
* Visual Studio 2019

## Cloning the repository and downloading dependencies

Clone the repo and install the submodules
```bash
git clone https://github.com/ION28/BLUESPAWN.git
cd BLUESPAWN
git submodule update --init --recursive
```

In a command prompt window in the BLUESPAWN main folder, run the following to install the project's dependencies
```cmd
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg.exe install cxxopts:x64-windows-static
.\vcpkg.exe install yara:x64-windows-static
.\vcpkg.exe install libzip:x64-windows-static
.\vcpkg.exe integrate install
cd ..
```
Note: If you want to build the x86 version of the client, you'll need to replace the x64 with x86 in the above commands.

## Working on code

Checkout a new branch (off of develop)
```bash
git checkout develop
git checkout -b new-branch-name
```

Open Visual Studio, and then open the solution file, BLUESPAWN.sln