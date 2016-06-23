### DllImport
> * **For loading and linking binaries at Runtime**
> ```
> using System.Runtime.InteropServices;
> ...
> [DllImport("disk0/main.o", EntryPoint = "AddTwoNumbers")]
> public static extern uint Hello(int a, int b);
> ...
> Console.WriteLine(Hello(1, 2));
> ```
> **_dllName_**: Absolute path to binary in mounted device.<br>
> **EntryPoint**_(optional)_: Name of symbol to load. If not set then Compiler will pickup method base name (i.e. Hello).<br>
> **CallingConvention**: Leave empty if calling Atomix compiled binaries. And set it to ```CallingConvention.StdCall``` for GCC compiled binaries<br>