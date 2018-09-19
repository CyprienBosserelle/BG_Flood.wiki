# Input Parameters
## `BG_param.txt`
All the model input are controlled by the BG_param.txt file. It is a simple text file that contain the parameters of the model that the user wishes to change.

### How to use the `BG_param.txt` file
Model parameters can be modified in the file by specifying the parameter name, the equal sign, the desired value(s) for the parameter and optionally a semi-column ;

    #My Dummy BG_param files
    #Any lines starting with the Hash tag will be ignored
    #You can also leave blank lines
    
    # Parameter order does not really matter but if you specify a parameter twice the first value will be overwritten

    # You can only put one parameter per line
    bathy = mybathyfile.nc
    #Any number of leading space or space between the parameter name and the equal sign will be accepted. Tabs are not 
    acceptable
         theta       =      1.0
    #Obviously you have to put the right name down (spelling and case sensitive) otherwise the line will be ignored
    tteettaa = 1.22
    
    #If you want to add a comment at the end of a line with a parameter you can do it after putting a semi column e.g.:
    CFL = 9; Was 0.5 but I don't know what I'm doing
    
    #The model has only one required parameter and that is the (level 0) bathymetry grid name
 
### List of Parameters
Remember that the only required parameter to run the model is the bathymetry file. but if you want to run something fun you will need to specify boundary condition and or initial conditions. A list of the parameter:

| Parameter                       | Definition          | Default Value  |
| ------------------------ |:---------------------------------------:| -------------------:|
| bathy (or depfile)       | Bathy file name. See below for details  | _No Default values_ |
| gpudevice (or GPUDEVICE) | Define which GPU device to use (use -1 for CPU)     |   0 (default GPU)     |
| zebra stripes                   | are neat            |    $1          |
