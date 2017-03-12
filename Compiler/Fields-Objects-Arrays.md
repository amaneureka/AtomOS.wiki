### Fields

> **Static Fields**
>    - Compiler add these type of field in BSS Segment.
>    - [Compiler.cs](https://github.com/amaneureka/AtomOS/blob/master/src/Compiler/Atomixilc/Compiler.cs) function: ```ProcessFieldInfo```.

> **Non-Static Fields**
>    - Memory is allocated in object's memory buffer.
>    - First non-static field entry starts just after object's metadata.
>    - Object Allocation and Initialization is handled by [Newobj.cs](https://github.com/amaneureka/AtomOS/blob/master/src/Compiler/Atomixilc/IL/Object/Newobj.cs)

### Objects

> **Value type**
>    - *Not Supported*
>
> **Reference type**
>
>![Object Model](http://i.imgur.com/eCB4XbQ.png)
>    - **Type**: Unique ID for object type
>    - **Flag**: ```(0x1 | FieldIsClassType << 2)```
>        - **FieldIsClassType**: Number of subfields which are ```ClassType```.
>    - **Memory Size**: Total size of object buffer in bytes.
>    - **Object Buffer**: Used for storing sub-fields value.

### Arrays
> Array is created by [Newarr.cs](https://github.com/amaneureka/AtomOS/blob/master/src/Compiler/Atomixilc/IL/Object/Newarr.cs)
>
>![Array Model](http://i.imgur.com/ZpevosP.png)
>    - **Type**: Unique ID for array element object type.
>    - **Flag**: ```0x2```
>    - **Length**: Number of elements in the array.
>    - **Size**: Storage size of type (array element).
>    - **Object Buffer**: Used for storing array elements.
