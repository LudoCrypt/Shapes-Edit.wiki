Welcome to the Shapes-Edit wiki!

Here is just commands.

**/shape** - This is the base command.

**/shape layer** - This is the base 'layer' command

* **add_layer **- Adds a shape.
* **subtract_layer **- Subtracts a shape.
* **intersect_layer **- Intersects a shape.
* **exclude_layer **- Excludes a shape.
* **dilate_layer **/ **scale_layer **- Scales the shape based on X, Y, and Z scales
* **rotate_degrees_layer **- Rotates a shape based on X, Y, and Z rotations in degrees (0-360) format.
* **rotate_layer **- Rotates a shape in Quaternation format.
* **bend_layer **- Bends a shape based on how much to bend in degrees format, how tall it is, and what Axis to bend on.
* **helix_bend_layer **- Bends a shape in a helix bend based on how tall each loop is, how big the helix radius is, and what Axis to bend on.
* **translate_layer **- Moves a shape's X, Y, and Z coords based on a position value. This does not Set, this Moves. Shapes automatically start at (0, 0, 0)
* **noise_translate_layer **- Translate layer, but randomly moves it based on its position and how much it moves.

**/shape finish** - Finalizes the shape and is ready for validation and filling.

**/shape finish validate** - Validates the shape for each position.

* **air **- Valid if the position is in air.
* **blacklist **- Valid if the block at the position is not in the BlackList. List format is a number for how big the list is, then the corresponding blocks.
* **safelist **- Valid if the block at the position is in the SafeList. List format is a number for how big the list is, then the corresponding blocks.

**/shape finish fill** - Fills the shape.

* **simple **- Fills in each valid position with a block.
* **random_simple **- Simple, but only with a certain chance to place a block.
* **list **- Fills in each valid position with random block from a list. List format is a number for how big the list is, then the corresponding blocks.

There are many shapes builtin in**to the game**.

* **rectangle **- Width and Height. (Square)
* **ellipse **- Width and Height. (Circle)
* **elliptical_prism **- Width, Height, and Depth. (Tube)
* **rectangular_prism **- Width, Height, and Depth. (Cube)
* **triangular_prism **- Width, Height, and Depth.
* **rectangular_pyramid **- Width, Height, and Depth.
* **elliptical_pyramid **- Width, Height, and Depth. (Cone)
* **ellipsoid **- Width, Height, and Depth. (Sphere)
* **hemi_ellipsoid **- Width, Height, and Depth. (Half of Sphere)