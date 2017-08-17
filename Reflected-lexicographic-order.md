In GoTools, the reflected lexicographic order [1], denoted by <, is used for unrolling multidimensional arrays of coefficients and weights in a linear vector. This order is derived from the lexicographic order by inverting the internal order of the indices. Explicitly for a double array,

$$ (a_1, a_2) < (b_1, b_2)\qquad \Longleftrightarrow\qquad  a_2 < b_2\quad \text{or}\quad (a_2 = b_2\quad \text{and}\quad a_1 < b_1)$$


[1] http://oeis.org/wiki/Orderings#Reflected_lexicographic_order