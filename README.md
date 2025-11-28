# 1.Introduction

Correctness of our key exchange scheme is based on the strong law of large numbers. There
are many (slightly) different statements with this name; we use the following statement from
[1, Section 8.4]:

**Theorem 1**. Let $X_1, X_2, . . .$ be a sequence of independent identically distributed random
variables, each having a finite mean µ = $E[X_i]$. Then, with probability 1,
$\frac{1}{n} (X_1 + X_2 + . . . + X_n)$ converges to µ as n → ∞.

**Remark 1**. The convergence alluded to in Theorem 1 is rather slow. However, since in our
situation µ = 0, we have that $\frac {1}{c·n} (X_1 + X_2 + . . . + X_n)$ converges to µ = 0 as n → ∞, for
any c ≥ 1. We will use this “calibrating coefficient” c to somewhat compensate for the slow
convergence.

We note that one may be tempted to use a large coefficient c to compensate even more,
but then the spread of possible values of the shared secret key in our scheme may become
too small, which is not good for security. This has to be kept in mind when selecting a
combination of the parameters n and c.

# 2. The scheme
Our scheme is as follows.

**2.1. The offline phase.** In the offline phase, Alice and Bob agree on some public data and
then generate their private and public keys.

**Public data:** a large integer n and a small integer c ≥ 1 that we call a “calibrating
coefficient”, see Remark 1.

**Private and public keys:** Alice generates a private matrix A from $GL_2(\mathbb{Q})$ and Bob
generates a private matrix B from $GL_2(\mathbb{Q})$. Alice also generates two public 2 × 2 matrices
$U_j$ over $\mathbb{Q}$ and Bob generates two public 2×2 matrices $V_j$ over $\mathbb{Q}$ with the following properties:

(a) the traces of all the matrices $AU_j$ are independent identically distributed random variables with the mean 0;

(b) the traces of all the matrices $V_jB$ are independent identically distributed random variables with the mean 0.
  
  Probability distributions used by Alice and Bob can be private.
Public keys: Alice publishes the matrices $U_j$ and Bob publishes the matrices $V_j$.

2.2. **The online phase: key exchange protocol**.

**1A.** Alice selects random coefficients $a_1, a_2$ from the set {±0.1, ±0.11, ±0.12, . . . , ±1.99, ±2}
and sends the matrix X = A + $a_1V_1 + a_2V_2$ to Bob.

**1B.** Bob selects random coefficients $b_1, b_2$ from the set {±0.1, ±0.11, ±0.12, . . . , ±1.99, ±2}
and sends the matrix Y = B + $b_1U_1 + b_2U_2$ to Alice.

**2A.** Alice generates and then adds, to the matrix Y, (n − 2) different matrices $U_i$ such that
the traces of all the matrices $AU_i$ are independent identically distributed random variables
with the mean 0. The distribution should be the same as for matrices $AU_j$
in the offline
phase.
  Alice then multiplies the result by her private matrix A on the left, divides the obtained
matrix by c ·n, computes the trace of the obtained matrix, and rounds to the nearest integer.
Denote the final result by $K_A$.

**2B.** Bob generates and then adds, to the matrix X, (n − 2) different matrices $V_i$ such that
the traces of all the matrices $V_jB$ are independent identically distributed random variables
with the mean 0. The distribution should be the same as for matrices VjB in the offline
phase.
Bob then multiplies the result by his private matrix B on the right, divides the obtained
matrix by c ·n, computes the trace of the obtained matrix, and rounds to the nearest integer.
Denote the final result by $K_B$.

**Rationale for correctness**: $K_A$ and $K_B$ both should be “very close” to the trace of
the matrix $\frac{1} {c·n} AB$ by the strong law of large numbers, which is why we expect that, with
probability close to 1, $K_A = K_B$.

# 3. Key generation
As far as key generation is concerned, we need to address the following questions:

**1**. How to generate the matrices $U_j$ and $V_j$ so that the traces of the matrices $AU_j$ and $V_jB$,
respectively, have the desired distributions?

**2**. How to sample a matrix from $GL_2(\mathbb{Q})$?

  To answer (1), Alice would do the following. She would first generate matrices $\overline{U}_j$ whose
entries are distributed as follows. We suggest using uniform distribution on a private interval
$[0, m_a]$ for the entry in the upper left corner and uniform distribution on the interval $[−m_a, 0]$
for the entry in the lower right corner. The remaining two entries are uniformly distributed
on a private interval [0, a]. Here the numbers $m_a$ and a are private.
Then Alice would multiply each $\overline{U}_j$ by the matrix $A^{−1}$ on the left: $U_j = A^{-1}\overline{U}_j$.
Bob would do a similar thing: $V_j =\overline{V}_jB^{−1}$, where entries of $\overline{V}_j$ are distributed similarly
to entries of $\overline{U}_j$, but with private $m_b$ and b in place of $m_a$ and a, respectively.
To answer (2), 

# 4. Suggested Parameters and Public Key size

Parameters of the scheme are:

(1) Public integer n. This is the most important parameter; it determines values of other
parameters. It should be large enough to make the strong law of large numbers work
as we want it to. We suggest n = 100, 000.

(2) The “calibrating coefficient” c = 5.

(3) With the suggested n = 100, 000, we recommend the parameters $m_a$ and $m_b$ (see
Section 3 for what they are) to be on the order of 200, and parameters a, b on the
order of 5000.

(4) The bound l on the (absolute value of) entries of the private matrices A and B. We
suggest l = 5000.

# 5. Possible Attacks 
Probably the most obvious thing for the adversary Eve to do is compute the matrix
$Z = \frac{1} {c·n}XY$ , where X and Y are the transmitted matrices. Then Eve would compute $tr(Z)$
and round it to the nearest integer. Denote the result by $K_E$.
The difference between $K_E$ and $K_A$ (or $K_B$) is the sum of the traces of matrices $V_jU_i$
, for all possible pairs of indices $(i, j)$. The expectation of this sum should be far from 0 because
References

$\begin{equation}
\begin{pmatrix} a & b \\ e & d 
\end{pmatrix} 
\begin{pmatrix} x & y \\ z & t \end{pmatrix} = 
\begin{pmatrix} ax + bz & ay + bt \\ ex + dz & ey + dt \end{pmatrix}
\end{equation}$

The trace of this matrix is $ax + bz + ey + dt$. The expectation of this trace (for suggested
parameters) is on the order of 100·100+2500·2500+2500·2500+(−100)·(−100) = 12, 520, 000.
Then the expectation of $\frac{1}{c·n}(ax + bz + ey + dt)$ is about 25, and this is for just one pair of
matrices $(V_j, U_i)$.



[1] S. Ross, A first course in probability, 10th edition, 2019
