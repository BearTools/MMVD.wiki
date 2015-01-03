## Edit:
New vizualization.py file is introduced to project!

In order to use classes included in vizualization.py one need:

* map_of_magazine 
      
        map_ = \
            [
            [2, 2, 2, 2, 3],
            [1, "a", 3, "b", 3],
            [1, "c", 3, "d", 3],
            [1, "e", 3, "f", 3],
            [1, 4, 4, 4, 9],
            ]

* list_of_robots

        robots = ((0, 0), (1, 1), (2, 3), (4, 2))

In order to create instance of magazine:

        app = Visualization(map_)

Function introduces robots. Each of robots is given id number starting from 0. Can be used to introduce all robots at the same time as well as to introduce any number of robots at the same time.

        app.draw_robots(robots) 


in order to run animation one must specify two lists:

* List of all robots positions that are to be updated. List can consist of any number of valid robot direction pairs. Robots are accessed by id number given to them during draw_robots call. Directions are encoded in standard way : 1=up, 2=right, 3=down, 4=left

        update_robots = [ [0, 2], [1, 2], [2, 3], [3, 3] ]

* List of all shelfs positions that are to be updated. List can consist of any number of valid shelf direction pairs. Shelfs are accessed by their name form map_ eg : "a", "b", "c"...  Directions are encoded in standard way : 1=up, 2=right, 3=down, 4=left
Every shelf can be hidden in that case direction equals to 0

        update_shelfs = [ ["d", 2] ]
 

In order to animate one calls :

        app.animate(update_robots, update_shelfs)

Animation ends with 

        app.end()


## old visualization classes usage

Below is quick guide on how to use visualization tool for wearhouse
    
1. Specify dimensions of magazine 

        magazine = Magazine(width, height)

    width = number of columns in array

    height = number of rows in array

    Each dimension must be bigger or equal to 1 otherwise

2. Start loop 

    Create or load array representing magazine at each moment dimensions of array must agree with dimensions of magazine

         magazine.update(array, robot_list)

    Forces new magazine to be displayed

3.    end of loop
 
          magazine.end()

   Properly closes all active handlers.  


update function has to recive information about position (and orientation?) of robots as well as information if given robot is carying a shelf and if so which shelf (a-z, A-Z).

*Format*

each robot is represented as a row in a matrix


       robot_list = ([ [1, 2], [2, 3], ])

Robot1 is on position (1, 2) 

Robot2 is on position (2, 3) 
