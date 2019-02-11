<p align="center">
  <img src="http://stagl.cz/imageHosting/simplex/plan.png"/>
</p>

This chapter covers pathfinding and motion planning functions. It is a common scenario to have an object navigate trough a "maze" from point A to point B. Whenever you encounter this need, `mp_` prefixed functions come in handy. There are several algorithms included and it is very important to choose the one which suits the problem the best. Linear functions are the simplest ones - object will try to navigate in a straight line to a target specified and in case an obstacle is encountered it stops. Grid is an A* algorithm implementation, space is divided into cells of desired size and marked as _empty_ or _filled_. An algorithm then computes a shortest path to the target location (in case a path exists) and then returns this path. Grid has been optimized using a fast heap implementation, therefore the performance scales well with the grid size. When about to use the function - always think whether it is more efficient to create one large grid that will be shared among your objects or create a grid for each instance. A large number of grids takes a lot of RAM. 


# Motion planning Functions

## Linear
* [mp_linear_step](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_linear_step)
* [mp_linear_object](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_linear_object)
* [mp_linear_objects](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_linear_objects)
* [mp_linear_path](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_linear_path)

## Grid
* [mp_grid_clear](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_grid_clear)
* [mp_grid_set_instance](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_grid_set_instance)
* [mp_grid_set_cell](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_grid_set_cell)
* [mp_grid_path](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_grid_path)
* [mp_grid_draw](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_grid_draw)
* [mp_grid_create](https://github.com/lofcz/SimplexRpgEngine/wiki/mp_grid_create)
* [intercept_course](https://github.com/lofcz/SimplexRpgEngine/wiki/intercept_course)