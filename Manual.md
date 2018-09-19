# Input Parameters
## `BG_param.txt`
All the model input are controlled by the BG_param.txt file. It is a simple text file that contain the parameters of the model that the user wishes to change.

### How to use the `BG_param.txt` file
Model parameters can be modified in the file by specifying the parameter name, the equal sign, the desired value(s) for the parameter and optionally a semi-column ;

    #My Dummy BG_param files
    #Any lines starting with the Hash tag will be ignored
    
    #You can also leave blank lines
    
    # You can use the traditional XBeach way of specifying the parameter
    # Remenber that you can only put one parameter per line
    gamma = 0.4
    #Any number of leading space or space between the parameter name and the equal sign will be accepted. Tabs are not 
    acceptable
         beta       =      0.15
    #Obviously you have to put the right name down (spelling and case sensitive) otherwise the line will be ignored
    bbeettaa = 0.22
    
    #If you want to add a comment at the end of a line with a parameter you can do it after putting a semi column
    n = 9; Was 10 before
    
    #XBGPU has only one required parameter and that is the bathymetry grid name
 
### List of Parameters