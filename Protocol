import numpy as np
import random

# Function generating rational entries for
def generate_rational_entries(m = 100):
    aa = random.choice([i for i in range(1, m)])
    bb = random.choice([i for i in range(1, m) if i != 0])
    cc = random.choice([i for i in range(1, m)])
    dd = random.choice([i for i in range(1, m) if i != 0])
    ee = random.choice([i for i in range(1, m)])
    ff = random.choice([i for i in range(1, m) if i != 0])
    gg = random.choice([i for i in range(1, m)])
    hh = random.choice([i for i in range(1, m) if i != 0])


# Rounding to 5 decimal places
    e_11 = float(f"{aa / bb:.5f}")
    e_12 = float(f"{cc / dd:.5f}")
    e_21 = float(f"{ee / ff:.5f}")
    e_22 = float(f"{gg / hh:.5f}")

    return e_11, e_12, e_21, e_22

# Generating GL2(Q) matrix
def generate_gl2q_matrix(l):
    G = np.array([[1, 1.2], [0, 1]])
    H = np.array([[1, 0], [-1.2, 1]])

    Matrix = np.identity(2, dtype=int)
    while np.max(np.abs(Matrix)) < l:
        Matrix = Matrix @ (G if random.choice([True, False]) else H)
    return Matrix

# Inverse 2x2 GL2(Q) matrix group
def inverse_gl2q_matrix(Matrix):
    a, b = Matrix[0, 0], Matrix[0, 1]
    c, d = Matrix[1, 0], Matrix[1, 1]
    return np.array([[d, -b], [-c, a]])


# Generationg U_j and V_j matrices from the inverse

def generate_Uj_matrices(A_inv, m = 200, a = 50, count = 2):
  matrices = []

  for i in range(count):
    e_11, e_12, e_21, e_22 = generate_rational_entries(m)

    U_bar = np.array([[e_11, random.randint(0,a)],
                      [random.randint(0,a), e_22]])
    U = A_inv @ U_bar
    matrices.append(U)

  return matrices


def generate_Vj_matrices(B_inv, m = 200, b =50, count = 2):
  matrices = []

  for i in range(count):
    e_11, e_12, e_21, e_22 = generate_rational_entries(m)

    V_bar = np.array([[e_11, random.randint(0,b)],
                      [random.randint(0,b), e_22]
    ])
    V = V_bar @ B_inv
    matrices.append(V)

  return matrices


# Compute the shared keys
def compute_keys(matrix, additions, private_matrix, n , side ='left'):
  total = matrix.copy()

  for add in additions:
    total += add

  result = private_matrix @ total if side == 'left' else total @ private_matrix
  result = result / (5 * n)
  return np.trace(result)

# Computing a value for the 3rd party
def eve_key_trace (X, Y, n):
    combined = X @ Y
    result = combined / (5*n)
    return np.trace(result)

def main():
    n = 100000
    l = 5000

# Generating pricate matrices A and B
    A = generate_gl2q_matrix(l)
    B = generate_gl2q_matrix(l)
    A_inv = inverse_gl2q_matrix(A)
    B_inv = inverse_gl2q_matrix(B)

# Generate Large enough public key matrices

# these can be precomputed so its not an issue for them to be so large
    Uj = generate_Uj_matrices(A_inv, count = 100100)
    Vj = generate_Vj_matrices(B_inv, count = 100100)

# Step 1 sends X = A + a1*V1 + a2*V2

    a1 = random.choice([1, -1]) * random.randint(10, 200) / 100
    a2 = random.choice([1, -1]) * random.randint(10, 200) / 100

    a = [a1, a2]
    X = A.copy()
    X = X.astype(float)
    for i in range(2):
      if a[i]:
        X+= Vj[i]

# Step 2:Bob sends Y = B + b1*U1 + b2*U2

    b1 = random.choice([1, -1]) * random.randint(10, 200) / 100
    b2 = random.choice([1, -1]) * random.randint(10, 200) / 100

    b = [b1, b2]
    Y = B.copy()
    Y = Y.astype(float)
    for i in range(2):
      if b[i]:
        Y += Uj[i]

# Step 3 Alice computes KA
    Ui_extra = random.sample (Uj[2:], n-2)
    KA = compute_keys(Y, Ui_extra, A, n, side = 'left')

# Step 4 Bob computes KB
    Vi_extra = random.sample (Vj[2:], n-2)
    KB = compute_keys(X, Vi_extra, B, n, side = 'right')


# Step 5: Eve computes KE
    KE = eve_key_trace(X, Y, n)

# Printing the 2 matrices used to generate
    U_matrices = generate_Uj_matrices(A_inv, m=200, a=5000, count=2)
    V_matrices = generate_Vj_matrices(B_inv, m=200, b=5000, count=2)

    print("U matrices:")
    for i, U in enumerate(U_matrices):
      print(f"U_{i+1}:")
      print(Uj[i])

    print("V matrices:")
    for i, V in enumerate(V_matrices):
      print(f"V_{i+1}:")
      print(Vj[i])

    print("matrix X:")
    print(X)

    print("matrix Y:")
    print(Y)

    print(f"KE(Eve's key): {round((KE),5)}")
    print(f"Diff KA-KE: {round(abs(KA-KE),5)}")
    print(f"Diff KB-KE: {round(abs(KB-KE),5)}")

    print("Private matrix A:")
    print(A)
    print("Private matrix B:")
    print(B)
    print(f"KA: (Alice's key): {round(KA)}")
    print(f"KB: (Bob's key): {round(KB)}")
    print(f"Difference :{round(abs(KA-KB),5)}")


if __name__ == "__main__":
    main()
