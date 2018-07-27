# Matrix Documentation  

## Constructors
`Matrix()` - Default constructor. Initialilizes a 1 x 1 matrix with a value of 0.  

`Matrix(int row, int col)` - Initializes a `row` x `col` matrix with values of 0.  

`Matrix(int row, int col, double* data)` - Initializes a 'row' x 'col' matrix with unwraped values 'data'  

`Matrix(int row, int col, double** data)` - Initializes a 'row' x 'col' matrix with wraped values 'data'  

## Modifier Functions
'void set(int x, int y, double val)' - sets the value at position (`x`, `y`) with `val`  