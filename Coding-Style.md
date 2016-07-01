The article describes general coding style guidelines, which should be used for Atom code. These guidelines apply exclusively to C# source files.<br>
As much existing AtomOS code as possible should be converted to this style. Make sure you mark your progress on [Styling Issue](https://github.com/amaneureka/AtomOS/issues/10).
### File Structure
> * **Every AtomOS source code file should include a file header like this:**
> ```
> /*
> * PROJECT:          Atomix Development
> * LICENSE:          Copyright (C) Atomix Development, Inc - All Rights Reserved
> *                   Unauthorized copying of this file, via any medium is
> *                   strictly prohibited Proprietary and confidential.
> * PURPOSE:          ---
> * PROGRAMMERS:      Aman Priyadarshi (aman.eureka@gmail.com)
> */
> ```
> You may add yourself to the PROGRAMMERS section of a file if you did a major contribution to it and could take responsibility for the whole file or a part of it.
>
> * **Using section of C# file should follow these guidelines**
>     1. No unused block.
>     2. Internal namespace should come before external namespaces.
>     3. Internal namespaces and external namespaces should be separated by a new line.

### Indentation
> * **Indent with 4 spaces, don't use tabs!**

### Braces
> * **Always put braces ({ and }) on their own lines.**
> * **One-line control clauses _should not_ use braces.**
>
>     **_Right_**:
>     ```
>     if (condition)
>        DoSomething();
>     if (condition)
>     {
>        DoSomething();
>        DoSomethingElse();
>     }
>     ```
>
>     **_Wrong_**:
>     ```
>     if (condition) {
>        DoSomething();
>     }
>     if (condition)
>     {
>        // note, one liner clause should not have braces
>        DoSomething();
>     }
>     ```

### Naming
> * **Naming convention should follow CamelCase.**
> * **Precede Boolean values with meaningful verbs like "is" and "did" if possible and if it fits the usage.**
>
>     **_Right_**:
>     ```
>     bool IsValid;
>     ```
>
>     **_Wrong_**:
>     ```
>     bool Valid;
>     ```
> * **Prefix Method Parameters with 'a' and non-public non-static class fields with 'm'.**

### Spacing
> * **Space after if/while/do.**
> * **No spacing after method name of identifier or array modifier.**

### Commenting
> * **Avoid line-wasting comments**
> * **Leave space after forward slash.**
>
>     **_Right_**:
>     ```
>     // Allocate memory for future heap manager
>     // Find a suitable hole
>     ```
>
>     **_Wrong_**:
>     ```
>     //Allocate memory for future heap manager
>     //Find a suitable hole
>     ```
