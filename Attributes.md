### Assembly Attribute
> * **To Emit Assembly Stubs in Method**
>  - _[Read Here](https://github.com/amaneureka/AtomOS/wiki/Assembly-Attribute)_

### NoException Attribute
>```
> [AttributeUsage(AttributeTargets.Method, AllowMultiple = false, Inherited = false)]
> public class NoExceptionAttribute : Attribute
> {
>     public NoExceptionAttribute() { ... }
> }
>```
> It forces compiler to disable Exception check
>  - After calling a function, Compiler checks if ```ECX``` is **NULL** or not. NoException Attribute disables this feature
>  - It is useful for non-Atomixilc build code. like C-Library and other stuffs.
>  - It is recommended to Add **NoException** Attribute where ever **Assembly(false)** is used.

### Label Attribute
>```
> [AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
> public class LabelAttribute : Attribute
> {
>     public readonly string RefLabel;
>     public LabelAttribute(string label) { ... }
> }
>```
> * **Assign an identifier to the Method function**
>  - It does not change symbol name.
>  - Resolved internally by Compiler.
> * **Usage**
>  ```
>  [Label("Hello")]
>  internal static void Test() { ... }
>
>  // somewhere in assembly stub
>  new Call { DestinationRef = "Hello", IsLabel = true };
>  ```

### Plug Attribute
>```
> [AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
> public class LabelAttribute : Attribute
> {
>     public readonly string RefLabel;
>     public LabelAttribute(string label) { ... } 
> }
>```
> * **To manipulate generated symbol name**
>  - Basically It changes global symbol name for given method function.
> * **Example**
>  - C# Code (_without plug attribute_)
>  ```
>  internal static void Test() { ... }
>  ```
>  - Output
>  ```
>  System_Void_Test__:
>      ; ...
>  ```
>  - C# Code (_with plug attribute_)
>  ```
>  [Plug("Hello")]
>  internal static void Test() { ... }
>  ```
>  - Output
>  ```
>  Hello:
>      ; ...
>  ```