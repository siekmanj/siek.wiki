## Initialization
A 3x3 matrix can be created with the following line:

`double** matrix = create_matrix(3, 3);`

All of its entries will be initialized to 0. The matrix can be populated like a 2D array. Note that indices start at 0 instead of 1.

`matrix[0][1] = 12;`

The matrix can be converted in-situ to reduced row echelon form using `rref(double**, int, int)`. Note that `rref` does not work on square matrices, or matrices that are not dimensions of (n)x(n+1):

`rref(matrix, 3, 4)`


To get the transpose of a function, you can use `transpose(double***, int, int)`. The function requires a triple pointer because in C, pointers are passed by value and therefore cannot be changed inside of a function. Their contents, however, are fair game. I'm still a little confused about this, but the triple pointer works.

`double*** p = &create_matrix(8, 3);`

`transpose(p, 8, 3); //converts the matrix pointed to by p to its transpose`