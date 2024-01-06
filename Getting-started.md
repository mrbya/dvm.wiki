## Requirements

1. [Vivado Design Suite](https://www.xilinx.com/support/download.html)
2. [Perl](https://www.perl.org/get.html)
3. *[Vivado Install dir]/lib/win64.o* and *[Vivado Install dir]/bin* added to your **PATH**
4. have a **XILINX_PATH** env variable pointing to your Vivado install dir

## Installation

1. Download the latest release of **DVM** or clone the repository
2. Manually add dvm directory to your **PATH** and create an environment variable **dvmPath** pointing to your dvm directory **or** run `initDvm.bat` script

## Repo Contents

1. `dvm.pl` - DVM main script
2. `dvm.bat` - batchfile wrapper for `dvm.pl` to use on Windows
3. `pUtils.pm` - Perl package containing utility subroutines for `dvm.pl`
4. `initDvm.bat` - init script for adding dvm to **PATH** and adding **dvmPath** env variable
5. `templates` - directory containing file templates for **DVM**