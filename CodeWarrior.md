_CodeWarrior_ is the name of the compiler that Nintendo used for the Gamecube and the Wii. There were many builds of CodeWarrior for both consoles, so narrowing down to the compiler version and build that the developers used for _Super Mario Galaxy 1_ was difficult. There are a lot of things to consider when figuring out a compiler version:
* The build date. This can pinpoint when the game was compiled, so finding the most recent build near that build date has a chance to be the compiler
* The code generation (often shortened to _codegen_) can change slightly between versions. Trial and error shows what compilers _could_ work and what compilers _could not_ work.
* For the SDK libraries such as NW4R and RLV_SDK, the initialization functions for some libraries print out the compiler build.

For _Super Mario Galaxy 1_, a lot of testing has gone into finding the correct compiler for every library and also having the correct compiler arguments to match code perfectly.

| Library | Compiler Version Used (or closest) |
| -------- | ------- |
| Game (SMG1) | GC 3.0a3 |
| RVL_SDK | GC 3.0 |
| NW4R | GC 3.0 |
| JSystem | GC 3.0 |
| MSL | GC 3.0 |
| MetroTRK | GC 2.5 |