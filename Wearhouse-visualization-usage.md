Below is quick guide on how to use visualization tool for wearhouse
    
1. Specify dimensions of magazine
    **magazine = Magazine(width, height)**
    # width = number of columns in array
    a) each dimension must be bigger or equal to 1 otherwise
2. Start loop {
    a). Create/load array representing magazine at each moment
         # dimensions of array must agree with dimensions of magazine
         # width = number of columns in array
         # height = number of rows in array
    b) **magazine.update(array)**
         # forces new magazine to be displayed
    } #end of loop
3 **magazine.end()**
    #closes animation. Releases window handler.