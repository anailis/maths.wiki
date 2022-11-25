Matrices are vectors of column vectors. 

## Construct Matrices

`Matrix mat;`
Creates a matrix of dimension (1 x 1) and value 0.

`Matrix mat(int rows, int cols);`
Creates a zero matrix of dimension (rows x cols).

`Matrix mat(std::vector<std::vector<double>> data);`
Creates a matrix and initializes each element with the provided value, e.g. {{row1}, {row2}}

`Matrix::reassign(std::vector<std::vector<double>> data);`
Overwrite the contents of a matrix. 

`Matrix::tranpose()`
Transposes the matrix in-place. 

## Get Info on a Matrix

`Matrix::print();`
Print the matrix.

`Matrix::shape();`
Returns the shape of the matrix in a tuple (rows, cols).

`Matrix::contains();`
Returns the matrix as std::vector<std::vector<double>>.

`Matrix::rowCount();`
Returns the number of rows the matrix has.

`Matrix::columnCount();`
Returns the number of columns the matrix has. 

`Matrix::vectorType()`
Returns the vector type ("COLUMN" or "ROW"), if the object is a vector, otherwise returns "NONE". Scalars are "COLUMN" vectors by default. 

`Matrix::getElement(int row, int column)`
Get element at the position (row, column). 

## Basic Arithmetic 

`Matrix::dotProduct(std::vector<double> vec);`
If Matrix is a vector, calculates the dot product. 

`Matrix::multiply(double value);`
Multiplies the matrix by the scalar value.

`Matrix::multiply(std::vector<double> vec);`
Multiplies the matrix by the column vector vec: matrix * vec.

`Matrix + Matrix;`
Sums two matrices. 

`Matrix - Matrix;`
Subtracts two matrices. 