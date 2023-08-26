_Super Mario Galaxy 1_ statically links libraries from various places to build the final DOL. Below is a table that describes all of the libraries statically linked into the binary.
| Library | Language | Description |
| -------- | ------- | ------- |
| JSystem | C++ | A library meant to handle primitive types, heaps, linked lists, and 3D models. |
| MetroTRK | C / Assembly | A library that is meant to serve as a debugger to the **T**arget **R**esident **K**ernel. |
| MSL_C | C | The standard library that ships with CodeWarrior. Similar to _STL_. |
| MSL_C++ | C++ | The standard library that ships with CodeWarrior. Similar to MSL_C, but has C++ standard library types. |
| nw4r | C++ | NintendoWare 4 Revolution. Is only used for layouts in _Super Mario Galaxy 1_. |
| Runtime | C / C++ / Assembly | Defines functions that relate to runtime information, such as static ctors, etc... |
| RVL_SDK | C / Assembly | The SDK for Wii. Contains "OS" functions, DVD reading, and more. |
| RVLFaceLib | C | Contains functions and structures for Mii data. |