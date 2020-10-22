All of the commands spefic to Operations. Command names are in bold and parameters enclosed in <>. Optional parameters are enclosed in square brackets [].
***

**-list_all_operations**  
Aliases: ops, operations, list
Description:  
Displays a list of all operations currently stored for the server and their id.  

Example:   
> -list

**-list_operation** <operation_number>  
Aliases: op, operation, show
Parameters:
* operation_number: The id number of the operation to list.
Description:  
Displays the details for the spefic operation.

Example:   
> -show 1

**-new_operation** <operation_code> <difficulty_code> <size> <date> <time>  
Aliases: new, new_op, create, c
Parameters:
* operation_code: The 2-3 letter code for the operations. See next page for all codes.
* difficulty_code: The two letter difficulty codes for the operation. See next page for all codes.
* size: The size of the operation. The valid sizes are 4, 8, 16, 24.
* date: The date of the operation. Currently the only format accepted is dd/mm/yy.
* Time: The time in CEST that the operation will take place. Currently the only format accepted is hh:mm.
Description:  
Creates a new operation with the given parameters then attempts to pin the message to the channel. Inputs are validated against the accepted code lists and date and time inputs are checks to make sure the date has not passed. 

Example:   
> -new TFB MM 8 22/10/20 19:30


**-sign_up** <operation_number> <main_role> [<alt_role>]  
Aliases: sign, join
Parameters:
* operation_number: The id number of the operation to join.
* main_role: Main role to be signed up as. Valid roles are Tank, DPS or Healer. Also accepts short hand such as t, d, h.
* alt_role: Optional alternative role to be signed up as. Also accepts short hand such as t, d, h.
Description:  
Signs up to a given operation with the given roles.

Example:   
> -sign 1 Tank DPS