Great to see that you are interested in compiling Atom OS!

### System Requirements
> * **5GB Free DiskSpace**
> * **Internet (High Speed)**
> * **Windows 7 or later / Ubuntu**

### Build Platform
> * **Windows**
>    - Cygwin - https://www.cygwin.com/
> * **Linux (Ubuntu)**
>    - sudo apt-get install build-essential texinfo flex bison

### Building Toolchain ```i386-atomos``` (Est. 1hr)
> * **Download Atom OS Source Code**
> * **Make sure you have a working C compiler and following packages are installed**
>    - gcc-g++, perl, make, texinfo, flex, bison
>    - libgmp-devel, libmpc-devel, libmpfr-devel
>    - wget, patch
> * **```cd $root/src/Build ```**
> * **Execute ```Setup.sh -- install```**
> * **Sit back and relax!**

### Building Kernel (Est. 10 sec)
> * **```cd $root/src/Build ```**
> * **Execute ```Build.cmd```**
> * **Kernel Bootable CD-Rom Image: Output/AtomOS-Alfa.iso**
