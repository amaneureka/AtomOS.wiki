The article describes general coding style guidelines, which should be used for Atom Kernel code. These guidelines apply exclusively to C# source files.<br>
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

### Indentation
> * **Indent with 4 spaces, don't use tabs!**