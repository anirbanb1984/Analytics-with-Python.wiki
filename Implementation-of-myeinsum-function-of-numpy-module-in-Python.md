# Exercise 2: EINSUM
For this problem we ask you to build a function that reproduces the functionality of the einsum function in the
numpy package does, but you only need to implement a subset of its API. In summary, one should be able to
replace a call to your function with a call to numpy.einsum using the same arguments and get the same results.
In fact, this is how we plan to grade this exercise.
(http://docs.scipy.org/doc/numpy/reference/generated/numpy.einsum.html)
API
The einsum function in the numpy package offers several optional parameters. You only need to support the two
required parameters (subscripts, *operands) that we have discussed in class: subscripts is a string
representing the operations to be carried out, and operands is a list of numpy arrays.
Moreover, within subscripts you only need to implement the case where every dimension of every tensor
(including the output) is named explicitly. This means the number of characters for each array in the string
corresponds exactly to the number of dimensions of the corresponding numpy array, so you don't need to
implement broadcasting (ellipsis), nor extraction of the diagonal (repeated subscripts in one operand), nor use
the alphabetical order rule to infer the dimensions of the output.
Background
Remember that einsum is a generalization of matrix (two dimensional array) multiplication to higher
dimensional arrays. The input to einsum is a set of (numpy) arrays to “multiply” together, as well as a
specification of how exactly this multiplication is done: which dimensions of which array to multiply with each
other (specified in the left hand side of the arrow using the same name for dimension in different arrays), and
which ones to sum over (specified in the right hand side of the arrow as missing dimension names). This is
easiest to understand through an example: We will use the usual (two dimensional) matrix multiplication. In the
notation used by the einsum function, the subscript argument for this case would be written as “ij,jk->ik”, which
corresponds to the following mathematical calculation:
Note that i,j and k are arbitrary one-character names that we give to the dimensions of the various matrices, we
could have equally well have written “BA,AC->BC” or “12,23->13”
In the usual 2D matrix multiplication, one multiplies the elements of the second dimension of the first matrix A,
with the elements of the first dimension of the second matrix, B. One then sums over the newly created
dimension to produce a matrix, C as the final output.
Another example: to obtain the sum of all elements of one three-dimensional array we could write: “xyz->”. In
this case there is nothing to multiply, since there are no repeated indexes, but we sum over all 3 dimensions of
the input array, since there are 3 names on the left of the arrow that don't appear in the right of the arrow. The
output is a single number: it has zero dimensions.
Feel free to create more examples to test your code using the numpy version of this function, and asking in the
forum.
As a historical aside, we note that Albert Einstein first proposed the idea of giving the same name to two
different indexes in a mathematical expression to express summation in a concise form, hence the name of this
function.