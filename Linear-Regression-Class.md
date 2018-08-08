# LinearRegression Class
## Constructors
`LinearRegression()` - Default Constructor. Sets 2 features and initializes theta parameters randomly.  

`LinearRegression(int ft)` - Sets `ft` amount of features and initializes theta parameters randomly.  

`LinearRegression(double alpha)` - Sets the alpha parameter to `alpha`, sets 2 features, and initializes theta parameters randomly.  

`LinearRegression(int ft, double alpha)` - Sets `ft` amount of features, sets the alpha parameter to `alpha`, sets 2 features, and initializes theta parameters randomly.  

## Training Functions
`void train(Matrix X, Matrix y)` - Updates the theta values based on the values of `X` and `y` using a single iteration of gradient descent.  

`void train(Matrix X, Matrix y, double lambda)` - Updates the theta values based on the values of `X` and `y` using a single iteration of gradient descent with a specified value of `lambda`.  

`void trainNormal(Matrix X, Matrix y)` - Updates the theta values based on the values of `X` and `y` using the normal equation.

`void trainNormal(Matrix X, Matrix y, double lambda)` - Updates the theta values based on the values of `X` and `y` using the normal equation with a specified value of `lambda`.