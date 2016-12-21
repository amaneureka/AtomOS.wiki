### Assembly Attribute
> * **To Emit Assembly Stubs in Method**
>  - _[Read Here](https://github.com/amaneureka/AtomOS/wiki/Assembly-Attribute)_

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