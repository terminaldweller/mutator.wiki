The lazy constructors are inside wasm.lua.
```lua
local wasm = require("wasm")
```
## __init_expr_t__:

### _getter fields_:
init_expr_t:size() -- return type: integer<br/>
init_expr_t:code() -- return type: string<br/>

### _setter fields_:
set_init_expr_t:size() -- arg type: integer<br/>
set_init_expr_t:code() -- arg type: string<br/>

### _constructors_:
init_expr_t:new() -- needs all the args<br/>
init_expr_t() -- lazy constructor<br/>


## __resizable_limit_t__:

### _getter fields_:
resizable_limit_t:flags() -- return type: integer<br/>
resizable_limit_t:initial() -- return type: integer<br/>
resizable_limit_t:maximum() -- return type: integer<br/>

### _setter fields_:
set_resizable_limit_t:flags() -- arg type: integer<br/>
set_resizable_limit_t:initial() -- arg type: integer<br/>
set_resizable_limit_t:maximum() -- arg type: integer<br/>

### _constructors_:
resizable_limit_t:new() -- needs all the args<br/>
resizable_limit_t() -- lazy constructor<br/>


## __global_type_t__:

### _getter fields_:
global_type_t:value_type() -- return type: integer<br/>
global_type_t:mutability() -- return type: integer<br/>

### _setter fields_:
set_global_type_t:value_type() -- arg type: integer<br/>
set_global_type_t:mutability() -- arg type: integer<br/>

### _constructors_:
global_type_t:new() -- needs all the args<br/>
global_type_t() -- lazy constructor<br/>


## __table_type_t__:

### _getter fields_:
table_type_t:element_type() -- return type: integer<br/>
table_type_t:resizable_limit() -- return type: resizable_limit_t<br/>

### _setter fields_:
set_table_type_t:element_type() -- arg type: integer<br/>
set_table_type_t:resizable_limit() -- arg type: resizable_limit_t<br/>

### _constructors_:
table_type_t:new() -- needs all the args<br/>
table_type_t() -- lazy constructor<br/>


## __memory_type_t__:

### _getter fields_:
memory_type_t:resizable_limit() -- return type: resizable_limit_t<br/>

### _setter fields_:
set_memory_type_t:resizable_limit() -- arg type: resizable_limit_t<br/>

### _constructors_:
memory_type_t:new() -- needs all the args<br/>
memory_type_t() -- lazy constructor<br/>


## __W_Type_Section_Entry__:

### _getter fields_:
W_Type_Section_Entry:form() -- return type: integer<br/>
W_Type_Section_Entry:param_count() -- return type: integer<br/>
W_Type_Section_Entry:param_types() -- return type: param_types_t<br/>
W_Type_Section_Entry:return_count() -- return type: integer<br/>
W_Type_Section_Entry:return_types() -- return type: return_types_t<br/>

### _setter fields_:
set_W_Type_Section_Entry:form() -- arg type: integer<br/>
set_W_Type_Section_Entry:param_count() -- arg type: integer<br/>
set_W_Type_Section_Entry:param_types() -- arg type: param_types_t<br/>
set_W_Type_Section_Entry:return_count() -- arg type: integer<br/>
set_W_Type_Section_Entry:return_types() -- arg type: return_types_t<br/>

### _constructors_:
W_Type_Section_Entry:new() -- needs all the args<br/>
W_Type_Section_Entry() -- lazy constructor<br/>


## __W_Type_Section__:

### _getter fields_:
W_Type_Section:count() -- return type: integer<br/>
W_Type_Section:entries() -- return type: entries_t<br/>

### _setter fields_:
set_W_Type_Section:count() -- arg type: integer<br/>
set_W_Type_Section:entries() -- arg type: entries_t<br/>

### _constructors_:
W_Type_Section:new() -- needs all the args<br/>
W_Type_Section() -- lazy constructor<br/>


## __W_Import_Section_Entry__:

### _getter fields_:
W_Import_Section_Entry:module_length() -- return type: integer<br/>
W_Import_Section_Entry:module_str() -- return type: string<br/>
W_Import_Section_Entry:field_len() -- return type: integer<br/>
W_Import_Section_Entry:field_str() -- return type: string<br/>
W_Import_Section_Entry:kind() -- return type: integer<br/>
W_Import_Section_Entry:type() -- return type: type_t<br/>

### _setter fields_:
set_W_Import_Section_Entry:module_length() -- arg type: integer<br/>
set_W_Import_Section_Entry:module_str() -- arg type: string<br/>
set_W_Import_Section_Entry:field_len() -- arg type: integer<br/>
set_W_Import_Section_Entry:field_str() -- arg type: string<br/>
set_W_Import_Section_Entry:kind() -- arg type: integer<br/>
set_W_Import_Section_Entry:type() -- arg type: type_t<br/>

### _constructors_:
W_Import_Section_Entry:new() -- needs all the args<br/>
W_Import_Section_Entry() -- lazy constructor<br/>


## __W_Import_Section__:

### _getter fields_:
W_Import_Section:count() -- return type: integer<br/>
W_Import_Section:entries() -- return type: entries_t<br/>

### _setter fields_:
set_W_Import_Section:count() -- arg type: integer<br/>
set_W_Import_Section:entries() -- arg type: entries_t<br/>

### _constructors_:
W_Import_Section:new() -- needs all the args<br/>
W_Import_Section() -- lazy constructor<br/>


## __W_Function_Section__:

### _getter fields_:
W_Function_Section:count() -- return type: integer<br/>
W_Function_Section:types() -- return type: types_t<br/>

### _setter fields_:
set_W_Function_Section:count() -- arg type: integer<br/>
set_W_Function_Section:types() -- arg type: types_t<br/>

### _constructors_:
W_Function_Section:new() -- needs all the args<br/>
W_Function_Section() -- lazy constructor<br/>


## __W_Table_Section__:

### _getter fields_:
W_Table_Section:count() -- return type: integer<br/>
W_Table_Section:entries() -- return type: entries_t<br/>

### _setter fields_:
set_W_Table_Section:count() -- arg type: integer<br/>
set_W_Table_Section:entries() -- arg type: entries_t<br/>

### _constructors_:
W_Table_Section:new() -- needs all the args<br/>
W_Table_Section() -- lazy constructor<br/>


## __W_Memory_Section__:

### _getter fields_:
W_Memory_Section:count() -- return type: integer<br/>
W_Memory_Section:entries() -- return type: entries_t<br/>

### _setter fields_:
set_W_Memory_Section:count() -- arg type: integer<br/>
set_W_Memory_Section:entries() -- arg type: entries_t<br/>

### _constructors_:
W_Memory_Section:new() -- needs all the args<br/>
W_Memory_Section() -- lazy constructor<br/>


## __W_Global_Entry__:

### _getter fields_:
W_Global_Entry:type() -- return type: type_t<br/>
W_Global_Entry:init() -- return type: init_t<br/>

### _setter fields_:
set_W_Global_Entry:type() -- arg type: type_t<br/>
set_W_Global_Entry:init() -- arg type: init_t<br/>

### _constructors_:
W_Global_Entry:new() -- needs all the args<br/>
W_Global_Entry() -- lazy constructor<br/>


## __W_Global_Section__:

### _getter fields_:
W_Global_Section:count() -- return type: integer<br/>
W_Global_Section:globals() -- return type: globals_t<br/>

### _setter fields_:
set_W_Global_Section:count() -- arg type: integer<br/>
set_W_Global_Section:globals() -- arg type: globals_t<br/>

### _constructors_:
W_Global_Section:new() -- needs all the args<br/>
W_Global_Section() -- lazy constructor<br/>


## __W_Export_Entry__:

### _getter fields_:
W_Export_Entry:field_len() -- return type: integer<br/>
W_Export_Entry:field_str() -- return type: string<br/>
W_Export_Entry:kind() -- return type: integer<br/>
W_Export_Entry:index() -- return type: integer<br/>

### _setter fields_:
set_W_Export_Entry:field_len() -- arg type: integer<br/>
set_W_Export_Entry:field_str() -- arg type: string<br/>
set_W_Export_Entry:kind() -- arg type: integer<br/>
set_W_Export_Entry:index() -- arg type: integer<br/>

### _constructors_:
W_Export_Entry:new() -- needs all the args<br/>
W_Export_Entry() -- lazy constructor<br/>


## __W_Export_Section__:

### _getter fields_:
W_Export_Section:count() -- return type: integer<br/>
W_Export_Section:entries() -- return type: entries_t<br/>

### _setter fields_:
set_W_Export_Section:count() -- arg type: integer<br/>
set_W_Export_Section:entries() -- arg type: entries_t<br/>

### _constructors_:
W_Export_Section:new() -- needs all the args<br/>
W_Export_Section() -- lazy constructor<br/>


## __W_Start_Section__:

### _getter fields_:
W_Start_Section:index() -- return type: integer<br/>

### _setter fields_:
set_W_Start_Section:index() -- arg type: integer<br/>

### _constructors_:
W_Start_Section:new() -- needs all the args<br/>
W_Start_Section() -- lazy constructor<br/>


## __W_Elem_Segment__:

### _getter fields_:
W_Elem_Segment:index() -- return type: integer<br/>
W_Elem_Segment:offset() -- return type: offset_t<br/>
W_Elem_Segment:num_length() -- return type: integer<br/>
W_Elem_Segment:elems() -- return type: integer<br/>

### _setter fields_:
set_W_Elem_Segment:index() -- arg type: integer<br/>
set_W_Elem_Segment:offset() -- arg type: offset_t<br/>
set_W_Elem_Segment:num_length() -- arg type: integer<br/>
set_W_Elem_Segment:elems() -- arg type: integer<br/>

### _constructors_:
W_Elem_Segment:new() -- needs all the args<br/>
W_Elem_Segment() -- lazy constructor<br/>


## __W_Element_Section__:

### _getter fields_:
W_Element_Section:count() -- return type: integer<br/>
W_Element_Section:entries() -- return type: entries_t<br/>

### _setter fields_:
set_W_Element_Section:count() -- arg type: integer<br/>
set_W_Element_Section:entries() -- arg type: entries_t<br/>

### _constructors_:
W_Element_Section:new() -- needs all the args<br/>
W_Element_Section() -- lazy constructor<br/>


## __W_Local_Entry__:

### _getter fields_:
W_Local_Entry:count() -- return type: integer<br/>
W_Local_Entry:type() -- return type: integer<br/>

### _setter fields_:
set_W_Local_Entry:count() -- arg type: integer<br/>
set_W_Local_Entry:type() -- arg type: integer<br/>

### _constructors_:
W_Local_Entry:new() -- needs all the args<br/>
W_Local_Entry() -- lazy constructor<br/>


## __W_Function_Body__:

### _getter fields_:
W_Function_Body:body_size() -- return type: integer<br/>
W_Function_Body:local_count() -- return type: integer<br/>
W_Function_Body:locals() -- return type: locals_t<br/>
W_Function_Body:code() -- return type: string<br/>

### _setter fields_:
set_W_Function_Body:body_size() -- arg type: integer<br/>
set_W_Function_Body:local_count() -- arg type: integer<br/>
set_W_Function_Body:locals() -- arg type: locals_t<br/>
set_W_Function_Body:code() -- arg type: string<br/>

### _constructors_:
W_Function_Body:new() -- needs all the args<br/>
W_Function_Body() -- lazy constructor<br/>


## __W_Code_Section__:

### _getter fields_:
W_Code_Section:count() -- return type: integer<br/>
W_Code_Section:bodies() -- return type: bodies_t<br/>

### _setter fields_:
set_W_Code_Section:count() -- arg type: integer<br/>
set_W_Code_Section:bodies() -- arg type: bodies_t<br/>

### _constructors_:
W_Code_Section:new() -- needs all the args<br/>
W_Code_Section() -- lazy constructor<br/>


## __W_Data_Segment__:

### _getter fields_:
W_Data_Segment:index() -- return type: integer<br/>
W_Data_Segment:offset() -- return type: offset_t<br/>
W_Data_Segment:size() -- return type: integer<br/>
W_Data_Segment:data() -- return type: string<br/>

### _setter fields_:
set_W_Data_Segment:index() -- arg type: integer<br/>
set_W_Data_Segment:offset() -- arg type: offset_t<br/>
set_W_Data_Segment:size() -- arg type: integer<br/>
set_W_Data_Segment:data() -- arg type: string<br/>

### _constructors_:
W_Data_Segment:new() -- needs all the args<br/>
W_Data_Segment() -- lazy constructor<br/>


## __W_Data_Section__:

### _getter fields_:
W_Data_Section:count() -- return type: integer<br/>
W_Data_Section:entries() -- return type: entries_t<br/>

### _setter fields_:
set_W_Data_Section:count() -- arg type: integer<br/>
set_W_Data_Section:entries() -- arg type: entries_t<br/>

### _constructors_:
W_Data_Section:new() -- needs all the args<br/>
W_Data_Section() -- lazy constructor<br/>


## __Wasm_Module__:

### _getter fields_:
Wasm_Module:type_section() -- return type: type_section_t<br/>
Wasm_Module:import_section() -- return type: import_section_t<br/>
Wasm_Module:function_section() -- return type: function_section_t<br/>
Wasm_Module:table_section() -- return type: table_section_t<br/>
Wasm_Module:memory_section() -- return type: memory_section_t<br/>
Wasm_Module:global_section() -- return type: global_section_t<br/>
Wasm_Module:export_section() -- return type: export_section_t<br/>
Wasm_Module:start_section() -- return type: start_section_t<br/>
Wasm_Module:element_section() -- return type: element_section_t<br/>
Wasm_Module:code_section() -- return type: code_section_t<br/>
Wasm_Module:data_section() -- return type: data_section_t<br/>
Wasm_Module:W_Custom_Sections() -- return type: W_Custom_Sections_t<br/>
Wasm_Module:name() -- return type: string<br/>

### _setter fields_:
set_Wasm_Module:type_section() -- arg type: type_section_t<br/>
set_Wasm_Module:import_section() -- arg type: import_section_t<br/>
set_Wasm_Module:function_section() -- arg type: function_section_t<br/>
set_Wasm_Module:table_section() -- arg type: table_section_t<br/>
set_Wasm_Module:memory_section() -- arg type: memory_section_t<br/>
set_Wasm_Module:global_section() -- arg type: global_section_t<br/>
set_Wasm_Module:export_section() -- arg type: export_section_t<br/>
set_Wasm_Module:start_section() -- arg type: start_section_t<br/>
set_Wasm_Module:element_section() -- arg type: element_section_t<br/>
set_Wasm_Module:code_section() -- arg type: code_section_t<br/>
set_Wasm_Module:data_section() -- arg type: data_section_t<br/>
set_Wasm_Module:W_Custom_Sections() -- arg type: W_Custom_Sections_t<br/>
set_Wasm_Module:name() -- arg type: string<br/>

### _constructors_:
Wasm_Module:new() -- needs all the args<br/>
Wasm_Module() -- lazy constructor<br/>


_automatically generated by luatablegen._<br/>
