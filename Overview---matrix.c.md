* `create_matrix(int rows, int cols)`

  * Allocates memory and creates a 2D array containing a row*column matrix.


* `matrix_from_static_array(int rows, int cols, double input[][cols])`

  * Allocates memory and creates a 2D array from an existing static 2d array.


* `free_matrix(double **matrix, int rows, int cols)`

  * Deallocates the given matrix.


* `rref(double** matrix, int rows, int cols)`

  * Converts a given matrix to reduced row echelon form.


* `determinant(double** matrix, int rows, int cols)`

  * Calculates the determinant of an n*n matrix.

 
* `print_matrix(double **matrix, int rows, int cols)`

  * Prints a matrix to the terminal.


* `is_rref(double** matrix, int rows, int cols)`

  * Checks to see if a matrix is in reduced row echelon form.