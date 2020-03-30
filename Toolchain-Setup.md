# WORK IN PROGRESS

To ensure that every student has the chance to participate at the lab multiple ways are provided to setup a toolchain for the lab experiments on you personal computer.

## Overview

As they are very different to each other in terms of requirements and setup simplicity the following section
- Physical Computer with Ubuntu installation (Dual-Boot also possible), Recommended if you already have such system installed as the initial required steps are quite time consuming. Best choice if you want ideal rendering performance.
- Virtual Machine running Ubuntu, which can either be installed manually or imported by using a prepared Disk Image (RECOMMENDED for inexperienced students), Overheads exists due to virtualization, especially on older computers with very little RAM.
- Container-based Setup using a provided Docker image. Only for experienced users as  initial setup may be tricky. Much more lightweight than using Virtualbox.

After you have selected the way you want to setup your toolchain, you may choose an environment to develop in during the lab (Code/Compile/Debug/VersionControl). Not every way is feasible depending on your prior choice but  do not feel compelled to stick with a single development style.

- 100 % CMake/Makefile based in Command line using Text Editor (VIM, gEdit,...) [1,2]
- IDE based option, VSCode recommended, Eclipse noch 100% supported [1 Development/Compile/... on Host]
- IDE based Option, ? 2 with restrictions, Development/Compile/... on: Guest] SPLIT
- Remote Development using VSCode + SSH connection, development on the Host System, compilation, execution on Guest, Virtualbox only used for display
- Container based Development in Command Line, using makefile supplied in /docker/ directory [3]
- Container based Development using Docker Extension in VSCode on Host System [3]
TABELLE

## Detailed Explainations
- [Local Toolchain](Local-Toolchain)
- [Remote Toolchain](Remote-Toolchain)
