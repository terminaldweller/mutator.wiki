The xobjs module mostly provides convenience and/or lazy functions to access `load.py` from lua.<br/>

The module's source file is `/bruiser/lua-scripts/xobj.lua`.<br>
The module's name that you would need to use in lua is `xobj`.<br/>
To prevent any confusions, in this wiki entry, objects are objects as defined in an ELF file, not the OO objects. In other words, they are variables.<br/>
SO is short for shared object library.<br/>

Here's a list of the functions currently available:<br/>

getSO() :<br/>
Read in the shared object library's full name(i.e directory and name).

getGlobalTable():<br/>
Returns a table of the objects in the shared object library file. The keys are the name and the values are the object size.<br/>

printObjNames():<br/>
Print the names of all the functions.<br/>

printObjSizes():<br/>
Print the size of the objects.<br/>

printFuncNames():<br/>
Print the function names.<br/>

printFuncCode():<br/>
Print the machine code of the functions.<br/>

findMain():<br/>
Returns a number representing the index of the function named "main" in the table returned by `load.py` for the functions.<br/>

codeTables():<br/>
Returns a table of tables. The tables contain the machine code of all the functions inside the SO. The table keys are all numbers. The values are tables, and those tables contain the machine code. Each table entry is one byte.<br/>

codeTableByName(name)<br/>
Returns a table containing the machine code of the function names "name". The table keys are numbers.<br/>

codeTableByName_number()
printFuncSizes:()
Prints the sizes of the functions found in the So.<br/>

getTextSection():
Return the .text section in the ELF file.<br/>

getRODataSection():
Return the .rodata section in the ELF file.<br/>

CSDump(code):
Prints the assembly for table "code" using libcapstone. Each table entry is a number representing a single byte.<br/>