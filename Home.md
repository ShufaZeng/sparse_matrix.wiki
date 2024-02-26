Welcome to the sparse_matrix wiki!
Here are some methods for handling sparse matrices.

1. What are the right-looking and left-looking methods for LU decomposition?
* LU decomposition
> 當我們要將一個 A矩陣，分解成下三角矩陣(L)和上三角矩陣(U)的乘積時(這件事一定做的到)，因為我們其實在考慮一個有n^2個限制條件，有n^2+n個未知數的問題。我們有(n^2+n)個未知數，但只有n^2個限制條件，所以我們可以假設其中某n個元素為特定值，以求出其它位置的值。
`    if (ipv6LanEnable)
    {
        IPv6_PrefixType = json_object_get_string(json_object_object_get(Jobj, "IPv6_PrefixType"));
        if(json_object_object_get(Jobj, "IPv6_PrefixType")){
        if(!strcmp(IPv6_PrefixType, "Static"))
            ip6PreTypeStatic = true;
        }
    }`

Left-Looking Algorithm
https://www.netlib.org/utk/papers/outofcore/node4.html

Right-Looking Algorithm(Gaussian Elimination)
https://www.netlib.org/utk/papers/outofcore/node3.html

2. 為什麼解矩陣需要做 pivoting？
3. Sparse matrix 的 triplet, CSC 資料結構是什麼? 
用C語言說明如何做出 CSC 矩陣的 matrix multiply vector (i.e. demo A * x)
Value-Compressed Sparse Column (VCSC): Sparse Matrix Storage for Redundant Data
https://arxiv.org/pdf/2309.04355.pdf

Sparse Matrices
https://www.gnu.org/software/gsl/doc/html/spmatrix.html

4. 如何用 GMRES解性方程式？FOM 和 GMRES 差異？
5. iterative method 中 jacobi method 的收斂速度怎麼算？
6. 如何用數值方法解微分代數方程式(i.e. DAE)？