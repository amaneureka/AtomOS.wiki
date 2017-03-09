Atom Compiler works on top of other available C# compiler like [.NET](https://msdn.microsoft.com/en-us/library/78f4aasd.aspx) or [Mono](www.mono-project.com). Core work like parsing language and converting it to corresponding CIL is done by these 3rd party compilers. Customer compiler built by us work on emitted CIL and generate target platform specific native assembly code. This assembly file is assembled by NAsm and Object code is generated which then linked to other libraries to produce final ELF image of kernel.

![Compiler Diagram](http://i.imgur.com/ODYT6MC.png)


### How to Invoke Atomix Compiler?
You need to build [Atomixilc](https://github.com/amaneureka/AtomOS/tree/master/src/Compiler/Atomixilc) project first. After this compiler's executable binary will be available in [/Bin](https://github.com/amaneureka/AtomOS/tree/master/src/Build) directory.
> **Command Line**
> ```
>    Atomixilc.exe -cpu x86 -i Atomix.Kernel_H.dll -o Kernel.asm -v -optimize
> ```
>    - **-cpu** : Only x86 supported. Other values ```x64```, ```ARM```
>    - **-i** : Comma Separated Input Assemblies
>    - **-o** : Output Assembly file name
>    - **-v** : Verbose Output
>    - **-optimize** : Invoke Optimizer
>    check [Build.sh](https://github.com/amaneureka/AtomOS/blob/master/src/Build/Build.sh)
