Welcome to the TheGameRazer Prototype wiki.

here you can learn how to make ROMs for the Prototype

if you goto [opcode info.txt](https://github.com/BILLPC2684/TGR-PRTO-Love2D/blob/BILLPC2684-v0.74b/opcode%20info.txt), there you can see all the opcodes and arguments required to know how to program a ROM...

to start to make a ROM you need to save this clip here as a `.lua` file(it is needed for the simple binary converter)...

`ROM = {				--vPC line for command exec.`

` 0x00,				--00 NUL [committed text]`

`}`

basicly just type the data you want to make if your confused on how to give arguments then you can do something like this
(using the `load` opcode as a demo.)

`ROM = {				--vPC line for command exec.`

` 0x01,0x00,0x00,0x4B		--01 LOAD A,0x4B(75) [Opcode, Length, REG, Value]`

`}`

if you need eny help explaining how this works you can contact the maker on the discord channel [here](https://discord.gg/PWAf8ek).
