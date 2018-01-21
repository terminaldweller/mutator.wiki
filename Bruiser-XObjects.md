First lets talk about what we mean when we say Xobject in this context.<br/>
An Xobject is a function's compiled code(machine language code) that is extracted from a shared object library.
You can load the function codes into bruiser, and then call them in from lua. Bruiser is not a library so this functionality is only limited to lua code that is being interpreted by bruiser.
Below you is a list of call you can make to get the function names, function code, global var names and global var sizes:<br/>
```lua

-- get the .so object names in a table
objload("elf_get_obj_names", "../bfd/test/test.so", "symbol_list")

-- get the .so object sizes in a table
objload("elf_get_obj_sizes", "../bfd/test/test.so", "symbol_list")

-- get the .so function names in a table
objload("elf_get_func_names", "../bfd/test/test.so", "symbol_list")

-- get the .so function code in a table of tables
objload("elf_get_func_code", "../bfd/test/test.so", "code_list")


```
Suppose we have the following C function in a shared library:<br>
```C

int add2(int a, int b) {return a+b;}

```

If we define a convenience function to return the code for a function by name like this:<br/> 
```lua

function codeTableByName_number(name)
  local return_table = {}
  local func_name_table = objload("elf_get_func_names", elf_file, "symbol_list")
  local code_table = objload("elf_get_func_code", elf_file, "code_list")
  for k,v in ipairs(func_name_table) do
    if v == name then
      for k1, v1 in ipairs(code_table[k]) do
        table.insert(return_table, v1)
      end
      return return_table
    end
  end
  return nil
end

```
