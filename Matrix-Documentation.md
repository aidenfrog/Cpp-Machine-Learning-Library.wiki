# Matrix Documentation  

## Constructors
`Matrix()` - Default constructor. Initialilizes a 1 x 1 matrix with a value of 0.  

`Matrix(int row, int col)` - Initializes a `row` x `col` matrix with values of 0.  

`Matrix(int row, int col, double* data)` - Initializes a 'row' x 'col' matrix with unwraped values 'data'  

`Matrix(int row, int col, double** data)` - Initializes a 'row' x 'col' matrix with wraped values 'data'  

`Matrix(string file)` - Reads in data from a file with the name `file` (with the extension if used), produced from the `toFile` function

## Modifier Functions
`void set(int x, int y, double val)' - sets the value at position (`x`, `y`) with `val`  

`void setRow(double* r, int loc)` - sets the row at position `loc` to the values in `r`  

`void setRow(Matrix m, int loc)` - sets the row(s) starting at position `loc` to the values contained in`m`  
 
`void map(double (*f)(double))` - Applies the function `f(double)` to every value in the matrix  

`Matrix addRow(double* row, int loc)` - Adds a new row at position `loc` in the matrix with the values contained in `row`* 

`Matrix addCol(double* col, int loc)` - Adds a new column at position `loc` in the matrix with the values contained in `col`*  

`Matrix addRow(Matrix row, int loc)` - Adds new rows starting at the position `loc` in the matrix with the values contained in `row`*

`Matrix addCol(Matrix col, int loc)` - Adds new columns starting at the position `loc` in the matrix with the values contained in `col`*  

`Matrix reshape(int row, int col)` - Changes the size of the matrix to be `row` x `col` in size with the same values (ordered top left -> bottom right) if `row` * `col` is equal to `rows` * `cols`*  

\* - returns a new matrix instead of directly modifying the object