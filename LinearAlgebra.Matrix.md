# LinearAlgebra.Matrix

`LinearAlgebra.Matrix(size, fill=0, indentity=None)`

* size can be an int, a tuple, or a list:
  * an int will create an int x int square matrix with every value being `fill`
  * a tuple of `(rows, columns)` will create a matrix of the corresponding dimensions also using the `fill`
  * a nested list such as `[[1,2],[3,4]]` will create a matrix where every nested list is a row in the matrix