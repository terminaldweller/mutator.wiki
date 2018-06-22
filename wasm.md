## __init_expr_t__:

### _getter fields_:
init_expr_t:size() -- integer<br/>
init_expr_t:code() -- string<br/>

### _setter fields_:
set_init_expr_t:size() -- integer<br/>
set_init_expr_t:code() -- string<br/>

### _constructors_:
init_expr_t:new() -- needs all the args<br/>
init_expr_t() -- lazy constructor<br/>


## __resizable_limit_t__:

### _getter fields_:
resizable_limit_t:flags() -- integer<br/>
resizable_limit_t:initial() -- integer<br/>
resizable_limit_t:maximum() -- integer<br/>

### _setter fields_:
set_resizable_limit_t:flags() -- integer<br/>
set_resizable_limit_t:initial() -- integer<br/>
set_resizable_limit_t:maximum() -- integer<br/>

### _constructors_:
resizable_limit_t:new() -- needs all the args<br/>
resizable_limit_t() -- lazy constructor<br/>


## __global_type_t__:

### _getter fields_:
global_type_t:value_type() -- integer<br/>
global_type_t:mutability() -- integer<br/>

### _setter fields_:
set_global_type_t:value_type() -- integer<br/>
set_global_type_t:mutability() -- integer<br/>

### _constructors_:
global_type_t:new() -- needs all the args<br/>
global_type_t() -- lazy constructor<br/>


## __table_type_t__:

### _getter fields_:
table_type_t:element_type() -- integer<br/>
table_type_t:resizable_limit() -- lightuserdata<br/>

### _setter fields_:
set_table_type_t:element_type() -- integer<br/>
set_table_type_t:resizable_limit() -- lightuserdata<br/>

### _constructors_:
table_type_t:new() -- needs all the args<br/>
table_type_t() -- lazy constructor<br/>


## __memory_type_t__:

### _getter fields_:
memory_type_t:resizable_limit() -- lightuserdata<br/>

### _setter fields_:
set_memory_type_t:resizable_limit() -- lightuserdata<br/>

### _constructors_:
memory_type_t:new() -- needs all the args<br/>
memory_type_t() -- lazy constructor<br/>


## __W_Type_Section_Entry__:

### _getter fields_:
W_Type_Section_Entry:form() -- integer<br/>
W_Type_Section_Entry:param_count() -- integer<br/>
W_Type_Section_Entry:param_types() -- lightuserdata<br/>
W_Type_Section_Entry:return_count() -- integer<br/>
W_Type_Section_Entry:return_types() -- lightuserdata<br/>

### _setter fields_:
set_W_Type_Section_Entry:form() -- integer<br/>
set_W_Type_Section_Entry:param_count() -- integer<br/>
set_W_Type_Section_Entry:param_types() -- lightuserdata<br/>
set_W_Type_Section_Entry:return_count() -- integer<br/>
set_W_Type_Section_Entry:return_types() -- lightuserdata<br/>

### _constructors_:
W_Type_Section_Entry:new() -- needs all the args<br/>
W_Type_Section_Entry() -- lazy constructor<br/>


## __W_Type_Section__:

### _getter fields_:
W_Type_Section:count() -- integer<br/>
W_Type_Section:entries() -- lightuserdata<br/>

### _setter fields_:
set_W_Type_Section:count() -- integer<br/>
set_W_Type_Section:entries() -- lightuserdata<br/>

### _constructors_:
W_Type_Section:new() -- needs all the args<br/>
W_Type_Section() -- lazy constructor<br/>


## __W_Import_Section_Entry__:

### _getter fields_:
W_Import_Section_Entry:module_length() -- integer<br/>
W_Import_Section_Entry:module_str() -- string<br/>
W_Import_Section_Entry:field_len() -- integer<br/>
W_Import_Section_Entry:field_str() -- string<br/>
W_Import_Section_Entry:kind() -- integer<br/>
W_Import_Section_Entry:type() -- lightuserdata<br/>

### _setter fields_:
set_W_Import_Section_Entry:module_length() -- integer<br/>
set_W_Import_Section_Entry:module_str() -- string<br/>
set_W_Import_Section_Entry:field_len() -- integer<br/>
set_W_Import_Section_Entry:field_str() -- string<br/>
set_W_Import_Section_Entry:kind() -- integer<br/>
set_W_Import_Section_Entry:type() -- lightuserdata<br/>

### _constructors_:
W_Import_Section_Entry:new() -- needs all the args<br/>
W_Import_Section_Entry() -- lazy constructor<br/>


## __W_Import_Section__:

### _getter fields_:
W_Import_Section:count() -- integer<br/>
W_Import_Section:entries() -- lightuserdata<br/>

### _setter fields_:
set_W_Import_Section:count() -- integer<br/>
set_W_Import_Section:entries() -- lightuserdata<br/>

### _constructors_:
W_Import_Section:new() -- needs all the args<br/>
W_Import_Section() -- lazy constructor<br/>


## __W_Function_Section__:

### _getter fields_:
W_Function_Section:count() -- integer<br/>
W_Function_Section:types() -- lightuserdata<br/>

### _setter fields_:
set_W_Function_Section:count() -- integer<br/>
set_W_Function_Section:types() -- lightuserdata<br/>

### _constructors_:
W_Function_Section:new() -- needs all the args<br/>
W_Function_Section() -- lazy constructor<br/>


## __W_Table_Section__:

### _getter fields_:
W_Table_Section:count() -- integer<br/>
W_Table_Section:entries() -- lightuserdata<br/>

### _setter fields_:
set_W_Table_Section:count() -- integer<br/>
set_W_Table_Section:entries() -- lightuserdata<br/>

### _constructors_:
W_Table_Section:new() -- needs all the args<br/>
W_Table_Section() -- lazy constructor<br/>


## __W_Memory_Section__:

### _getter fields_:
W_Memory_Section:count() -- integer<br/>
W_Memory_Section:entries() -- lightuserdata<br/>

### _setter fields_:
set_W_Memory_Section:count() -- integer<br/>
set_W_Memory_Section:entries() -- lightuserdata<br/>

### _constructors_:
W_Memory_Section:new() -- needs all the args<br/>
W_Memory_Section() -- lazy constructor<br/>


## __W_Global_Entry__:

### _getter fields_:
W_Global_Entry:type() -- lightuserdata<br/>
W_Global_Entry:init() -- lightuserdata<br/>

### _setter fields_:
set_W_Global_Entry:type() -- lightuserdata<br/>
set_W_Global_Entry:init() -- lightuserdata<br/>

### _constructors_:
W_Global_Entry:new() -- needs all the args<br/>
W_Global_Entry() -- lazy constructor<br/>


## __W_Global_Section__:

### _getter fields_:
W_Global_Section:count() -- integer<br/>
W_Global_Section:globals() -- lightuserdata<br/>

### _setter fields_:
set_W_Global_Section:count() -- integer<br/>
set_W_Global_Section:globals() -- lightuserdata<br/>

### _constructors_:
W_Global_Section:new() -- needs all the args<br/>
W_Global_Section() -- lazy constructor<br/>


## __W_Export_Entry__:

### _getter fields_:
W_Export_Entry:field_len() -- integer<br/>
W_Export_Entry:field_str() -- string<br/>
W_Export_Entry:kind() -- integer<br/>
W_Export_Entry:index() -- integer<br/>

### _setter fields_:
set_W_Export_Entry:field_len() -- integer<br/>
set_W_Export_Entry:field_str() -- string<br/>
set_W_Export_Entry:kind() -- integer<br/>
set_W_Export_Entry:index() -- integer<br/>

### _constructors_:
W_Export_Entry:new() -- needs all the args<br/>
W_Export_Entry() -- lazy constructor<br/>


## __W_Export_Section__:

### _getter fields_:
W_Export_Section:count() -- integer<br/>
W_Export_Section:entries() -- lightuserdata<br/>

### _setter fields_:
set_W_Export_Section:count() -- integer<br/>
set_W_Export_Section:entries() -- lightuserdata<br/>

### _constructors_:
W_Export_Section:new() -- needs all the args<br/>
W_Export_Section() -- lazy constructor<br/>


## __W_Start_Section__:

### _getter fields_:
W_Start_Section:index() -- integer<br/>

### _setter fields_:
set_W_Start_Section:index() -- integer<br/>

### _constructors_:
W_Start_Section:new() -- needs all the args<br/>
W_Start_Section() -- lazy constructor<br/>


## __W_Elem_Segment__:

### _getter fields_:
W_Elem_Segment:index() -- integer<br/>
W_Elem_Segment:offset() -- lightuserdata<br/>
W_Elem_Segment:num_length() -- integer<br/>
W_Elem_Segment:elems() -- integer<br/>

### _setter fields_:
set_W_Elem_Segment:index() -- integer<br/>
set_W_Elem_Segment:offset() -- lightuserdata<br/>
set_W_Elem_Segment:num_length() -- integer<br/>
set_W_Elem_Segment:elems() -- integer<br/>

### _constructors_:
W_Elem_Segment:new() -- needs all the args<br/>
W_Elem_Segment() -- lazy constructor<br/>


## __W_Element_Section__:

### _getter fields_:
W_Element_Section:count() -- integer<br/>
W_Element_Section:entries() -- lightuserdata<br/>

### _setter fields_:
set_W_Element_Section:count() -- integer<br/>
set_W_Element_Section:entries() -- lightuserdata<br/>

### _constructors_:
W_Element_Section:new() -- needs all the args<br/>
W_Element_Section() -- lazy constructor<br/>


## __W_Local_Entry__:

### _getter fields_:
W_Local_Entry:count() -- integer<br/>
W_Local_Entry:type() -- integer<br/>

### _setter fields_:
set_W_Local_Entry:count() -- integer<br/>
set_W_Local_Entry:type() -- integer<br/>

### _constructors_:
W_Local_Entry:new() -- needs all the args<br/>
W_Local_Entry() -- lazy constructor<br/>


## __W_Function_Body__:

### _getter fields_:
W_Function_Body:body_size() -- integer<br/>
W_Function_Body:local_count() -- integer<br/>
W_Function_Body:locals() -- lightuserdata<br/>
W_Function_Body:code() -- string<br/>

### _setter fields_:
set_W_Function_Body:body_size() -- integer<br/>
set_W_Function_Body:local_count() -- integer<br/>
set_W_Function_Body:locals() -- lightuserdata<br/>
set_W_Function_Body:code() -- string<br/>

### _constructors_:
W_Function_Body:new() -- needs all the args<br/>
W_Function_Body() -- lazy constructor<br/>


## __W_Code_Section__:

### _getter fields_:
W_Code_Section:count() -- integer<br/>
W_Code_Section:bodies() -- lightuserdata<br/>

### _setter fields_:
set_W_Code_Section:count() -- integer<br/>
set_W_Code_Section:bodies() -- lightuserdata<br/>

### _constructors_:
W_Code_Section:new() -- needs all the args<br/>
W_Code_Section() -- lazy constructor<br/>


## __W_Data_Segment__:

### _getter fields_:
W_Data_Segment:index() -- integer<br/>
W_Data_Segment:offset() -- lightuserdata<br/>
W_Data_Segment:size() -- integer<br/>
W_Data_Segment:data() -- string<br/>

### _setter fields_:
set_W_Data_Segment:index() -- integer<br/>
set_W_Data_Segment:offset() -- lightuserdata<br/>
set_W_Data_Segment:size() -- integer<br/>
set_W_Data_Segment:data() -- string<br/>

### _constructors_:
W_Data_Segment:new() -- needs all the args<br/>
W_Data_Segment() -- lazy constructor<br/>


## __W_Data_Section__:

### _getter fields_:
W_Data_Section:count() -- integer<br/>
W_Data_Section:entries() -- lightuserdata<br/>

### _setter fields_:
set_W_Data_Section:count() -- integer<br/>
set_W_Data_Section:entries() -- lightuserdata<br/>

### _constructors_:
W_Data_Section:new() -- needs all the args<br/>
W_Data_Section() -- lazy constructor<br/>


## __Wasm_Module__:

### _getter fields_:
Wasm_Module:type_section() -- lightuserdata<br/>
Wasm_Module:import_section() -- lightuserdata<br/>
Wasm_Module:function_section() -- lightuserdata<br/>
Wasm_Module:table_section() -- lightuserdata<br/>
Wasm_Module:memory_section() -- lightuserdata<br/>
Wasm_Module:global_section() -- lightuserdata<br/>
Wasm_Module:export_section() -- lightuserdata<br/>
Wasm_Module:start_section() -- lightuserdata<br/>
Wasm_Module:element_section() -- lightuserdata<br/>
Wasm_Module:code_section() -- lightuserdata<br/>
Wasm_Module:data_section() -- lightuserdata<br/>
Wasm_Module:W_Custom_Sections() -- lightuserdata<br/>
Wasm_Module:name() -- string<br/>

### _setter fields_:
set_Wasm_Module:type_section() -- lightuserdata<br/>
set_Wasm_Module:import_section() -- lightuserdata<br/>
set_Wasm_Module:function_section() -- lightuserdata<br/>
set_Wasm_Module:table_section() -- lightuserdata<br/>
set_Wasm_Module:memory_section() -- lightuserdata<br/>
set_Wasm_Module:global_section() -- lightuserdata<br/>
set_Wasm_Module:export_section() -- lightuserdata<br/>
set_Wasm_Module:start_section() -- lightuserdata<br/>
set_Wasm_Module:element_section() -- lightuserdata<br/>
set_Wasm_Module:code_section() -- lightuserdata<br/>
set_Wasm_Module:data_section() -- lightuserdata<br/>
set_Wasm_Module:W_Custom_Sections() -- lightuserdata<br/>
set_Wasm_Module:name() -- string<br/>

### _constructors_:
Wasm_Module:new() -- needs all the args<br/>
Wasm_Module() -- lazy constructor<br/>


automatically generated bt luatablegen.<br/>
