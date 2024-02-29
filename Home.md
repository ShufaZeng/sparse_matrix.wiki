Welcome to the sparse_matrix wiki!
Here are some methods for handling sparse matrices.

1. What are the right-looking and left-looking methods for LU decomposition?
> * LU decomposition
> > 我們將一個 A矩陣，分解成下三角矩陣(L)和上三角矩陣(U)的乘積，這件事一定做的到，因為其實這是在考慮一個有 (n^2)個限制條件，(n^2+n)個未知數的問題。我們有 (n^2+n)個未知數，但只有 (n^2)個限制條件，所以我們可以假設其中某n個元素為特定值，以求出其它位置的值。
> * Right-Looking Algorithm(類似 Gaussian Elimination)
> https://www.netlib.org/utk/papers/outofcore/node3.html
> > 每次處理 L的一行(column)和 U所對應的一列(row)。如果在處理時，將 L的對角線元素假設為1，這樣的方法稱為 Doolittle's factorization.
> > > Note: [Theorem] If Gaussian elimination can be performed on the linear system Ax=b without row interchanges, then the matrix A can be factored into A=LU.
> * Left-Looking Algorithm
> https://www.netlib.org/utk/papers/outofcore/node4.html
> > 每次處理 U的一行(column)和 L所對應的一行(column)。如果在處理時，將 U的對角線元素假設為1，這樣的方法稱為 Crout's factorization.
> * If A is real, symmetric, and positive-define, then U = L^T is possible, called Cholesky's factorization. 
> > Note: A matrix A is positive-definite if (x^T)Ax > 0 for any x does not equal to 0.

2. Why is pivoting necessary when solving matrices?
> * There exist rounding errors during computer calculations. Dividing a very small value may lead to errors that become uncontrollable. For this reason, we change the rows if we find that the coefficient of `x_i` is too small or is zero.
> * Method
> > (i) "pivoting": interchange the `ith` row with the `pth` row where `p` is `the smallest integer > i `and `a_pi` does NOT equal to `0`. 

> > (ii) "partial pivoting": select p such that it is greater than or equal to `i`, and assign `a_pi` to the maximum of `a_ji` for each `j`, where `j` ranges from `i` to `N`, including `i` and `N`.

> > (iii) "scaled pivoting": choose `p` by comparing the relative magnitudes of `a_ji` instead of the absolute magnitude. In other words, select `p` such that it is greater than or equal to `i`. `S_m` is defined as the maximum of the absolute value of `a_mj` for each `j`, where `j` ranges from `i` to `N`, including `i` and `N`. Then, the absolute value of `a_pi` divided by `S_p` is assigned to the maximum of the absolute value of `a_ji` divided by `S_j` for each `j`, where j ranges from `i` to` N`, including `i` and `N`.
> > > Note: "scaling" is used dor comparison but not really computed. 真正計算時，還是會使用原本的值，scaling只是用來比較要change哪一row。

> > (iv) "maximal pivoting": pivoting not only in rows but also in columns at `ith` step: search for `p`, `q` such that `p`, `q` is greater than or equal to `i` and the absolute value of `a_pq` is assigned to the maximum of the absolute value of `a_jk`, which `i` and `k` range from `i` to `N`, including `i` and `N`.
> > > Note 1: interchange the `i_th` row with the `p_th` row, and interchange the `i_th` column with the `p_th` column.

> > > Note 2: if we interchange the `i_th` column with the `p_th` column, then the new solution: `(x_1,x_2,...,x_p,...,x_i,...)` 

3. What are the triplet and CSC data structures for sparse matrices? Explain in C how to perform matrix-vector multiplication for a CSC matrix (i.e., demonstrate A * x).
* Coordinate Storage (COO)
> The coordinate storage format, also known as triplet format, stores triplets `(i,j,x)` for each non-zero element of the matrix. This notation means that the element of the matrix `A` is `A_ij = x`. The matrix is stored using three arrays of the same length, representing the row indices, column indices, and matrix data. For the reference matrix above, one possible storage format is `(row,column,data)`.

* Compressed Sparse Column (CSC)
> Compressed sparse column storage stores each column of non-zero values in the sparse matrix in a continuous memory block, keeping pointers to beginning of each column in that memory block, and storing the row indices of each non-zero element.
> The data and row arrays are of length `nnz` and are the same as the COO storage format. The `col_ptr` array has length `N+1`, and `col_ptr[j]` gives the index in data of the start of column `j`. Therefore, the `j-th` column of the matrix is stored in `data[col_ptr[j]], data[col_ptr[j] + 1], …, data[col_ptr[j+1] - 1]`. The last element of `col_ptr` is `nnz`.

* demonstrate A * x
> 

4. 如何用 GMRES解性方程式？FOM 和 GMRES 差異？
5. iterative method 中 jacobi method 的收斂速度怎麼算？
6. 如何用數值方法解微分代數方程式(i.e. DAE)？

1. Reference
> * https://ocw.aca.ntu.edu.tw/ntu-ocw/cou-file/110S101/110S101_CT04L01.pdf
> * Value-Compressed Sparse Column (VCSC): Sparse Matrix Storage for Redundant Data
https://arxiv.org/pdf/2309.04355.pdf
> * Sparse Matrices
https://www.gnu.org/software/gsl/doc/html/spmatrix.html
