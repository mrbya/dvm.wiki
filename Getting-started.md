## Requirements

1. [Vivado Design Suite](https://www.xilinx.com/support/download.html)
2. [Perl](https://www.perl.org/get.html)
3. *[Vivado Install dir]/lib/win64.o* and *[Vivado Install dir]/bin* added to your **PATH**
4. have a **XILINX_PATH** env variable pointing to your Vivado install dir

## Installation

1. Download the latest release of **DVM** or clone the repository
2. Run the `initDvm.bat` script **or** manually add dvm directory to your **PATH** and create an environment variable **dvmPath** pointing to your dvm directory

## Repo Contents

```
dvm
│   dvm.bat       //batchfile wrapper for dvm.pl
│   dvm.pl        //DVM main script
│   initDvm.bat   //init script for adding dvm to PATH and adding dvmPath env variable
│   LICENSE
│   pUtils.pm     //Perl package containing utility subroutines for dvm.pl
│   README.md
│
└───templates     //dvm project file templates
        dvmproject.conf.template
        dvm_compile_list.f.template
        dvm_tb_top.sv.template
        svmodule.sv.template
        test_list.f.template
        wfcfg.tcl.template
```