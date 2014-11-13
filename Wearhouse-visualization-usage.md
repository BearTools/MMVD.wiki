Below is quick guide on how to use visualization tool for wearhouse
    
1. Specify dimensions of magazine 

    `magazine = Magazine(width, height)`

    width = number of columns in array

    Each dimension must be bigger or equal to 1 otherwise

2. Start loop 

    Create or load array representing magazine at each moment dimensions of array must agree with dimensions of magazine

    width = number of columns in array 

    height = number of rows in array

    `magazine.update(array, robot_list)`

    Forces new magazine to be displayed

    end of loop

3. `magazine.end()`

   Properly closes all active handlers.  


update function has to recive information about position (and orientation?) of robots as well as information if given robot is carying a shelf and if so which shelf (a-z, A-Z).

*Format*

each robot is represented as a row in a matrix


    robot_list =

    ([

    [x_pos=1], [y_pos=2], [dir=1], [shelf_name=None],

    [x_pos=2], [y_pos=3], [dir=2], [shelf_name="a"],

    ])

Robot1 is on position (1, 2) headed up and is't carrying any shelf at the moment

Robot2 is on position (2, 3) headed right and is carrying a shelf named "a"

