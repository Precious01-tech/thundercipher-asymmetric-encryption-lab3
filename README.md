# Lab 3: Asymmetric Encryption (ThunderCipher)

**Platform:** [ThunderCipher](https://thundercipher.in)
**Lab:** Lab 3: Asymmetric Encryption
**Status:** Completed (all 5 flags captured)
**Environment:** Google Colab (Python 3, `sympy`, `hashlib`, `pycryptodome` / `cryptography`)

This repository documents my walkthrough, the attack techniques I used, and proof of completion for Lab 3, along with my notes from the Asymmetric Cryptography class.

> Flags are left out on purpose (none appear in the screenshots) so this write-up doesn't spoil the lab. It documents the method, not the answers.

---

## Completion Confirmation

**Achievement unlocked: ROOTED** (Operator: `precious`, Lab 3: Asymmetric Encryption)

![Lab 3 achievement certificate](certificate_precious_Lab_3__Asymmetric_Encryption.png)

---

## Part 1: Class Notes on Asymmetric Cryptography

### Why asymmetric cryptography exists
- **The key distribution problem:** with symmetric encryption, one shared key locks and unlocks the data. Sending that key over a network is risky, because an eavesdropper who captures it can read everything.
- **A linked key pair (1976, Diffie & Hellman):** the **public key** is shared openly and is used to lock data or verify signatures. The **private key** is kept secret and is used to unlock data or create signatures.
- **Intuition:** an open padlock that anyone can snap shut on a box, while only the holder of the matching private key can open it.

### One-way functions and RSA (1977, Rivest–Shamir–Adleman)
A trapdoor, or one-way, function is easy to compute forward and computationally hard to reverse without the trapdoor.

| Hard problem | Used by | Easy direction | Hard direction |
|---|---|---|---|
| Prime factoring | RSA | Multiply two large primes | Factor the modulus $n$ back into primes |
| Discrete logarithm | Diffie-Hellman, ECC | Exponentiate | Recover the exponent |

**RSA key generation:**
1. Pick two secret primes, $p$ and $q$.
2. Compute the modulus $n = p \times q$.
3. Compute Euler's totient $\phi(n) = (p - 1)(q - 1)$.
4. Choose a public exponent $e$ that is coprime to $\phi(n)$.
5. Compute the private exponent $d$ so that $(e \times d) \bmod \phi(n) = 1$.
6. Assemble the public key $(n, e)$ and the private key $(n, d)$.

**Practical note:** real-world RSA needs proper padding (OAEP for encryption, PSS for signatures). RSA can also run in reverse for digital signatures: sign with the private key, verify with the public key.

---

## Part 2: Lab 3 Walkthrough

### Flag 1: Standard RSA decryption
**Given:** $p$, $q$, $e$ and the ciphertext $c$.
**Method:**
1. Compute $n = p \cdot q$ and $\phi(n) = (p-1)(q-1)$.
2. Compute the private exponent $d = e^{-1} \bmod \phi(n)$.
3. Decrypt with $m = c^d \bmod n$.
4. Convert the number $m$ into bytes and read the text.

![Flag 1 solution](asymmetriclab3-1.png)

### Flag 2: Small public exponent (`e = 3`)
**Weakness:** when $e$ is small and $m^e < n$ (or wraps around $n$ only a few times), the modulus never really hides the message.
**Method:** take the exact $e$-th (cube) root of $c + k \cdot n$, trying small values of $k$, until the root is a whole number. That number is $m$, recovered without the private key.

![Flag 2 solution](asymmetriclab3-2.png)

### Flag 3: Close primes (Fermat factorization)
**Weakness:** $p$ and $q$ were chosen too close together.
**Method:**
1. Start with $a = \lceil \sqrt{n} \rceil$ and compute $b^2 = a^2 - n$.
2. If $b^2$ is not a perfect square, increase $a$ by 1 and repeat. With close primes this finishes quickly.
3. Recover $p = a - b$ and $q = a + b$, then decrypt as in Flag 1.

![Flag 3 solution](asymmetriclab3-3.png)

### Flag 4: Common modulus attack
**Weakness:** the same message $m$ was encrypted under the same modulus $n$ with two different exponents $e_1$ and $e_2$ where $\gcd(e_1, e_2) = 1$.
**Method:**
1. Use the Extended Euclidean Algorithm to find $u$ and $v$ with $u e_1 + v e_2 = 1$.
2. Compute $m \equiv c_1^{u} \cdot c_2^{v} \pmod n$. One of $u$ or $v$ is negative, so use the modular inverse of that ciphertext.

![Flag 4 solution](asymmetriclab3-4.png)

### Flag 5: Weak Diffie-Hellman parameters + AES-CBC
**Weakness:** the prime modulus $p$ was small enough for the discrete logarithm to be solved.
**Method:**
1. Use Baby-Step Giant-Step (BSGS) to recover a private exponent from a public value.
2. Compute the shared secret $S$.
3. Derive the AES key from $S$ (using a hash) and decrypt the AES-CBC ciphertext.

![Flag 5 solution](asymmetriclab3-5.png)

---

## Key Takeaways
1. Asymmetric cryptography solves key distribution, but only when the parameters are chosen well.
2. A small public exponent, close primes, a reused modulus or a small DH prime each break an otherwise sound algorithm.
3. Real RSA needs padding (OAEP or PSS), not "textbook" RSA.
4. Key sizes and parameter generation matter as much as the algorithm itself.

---

## Author
**Kehinde Precious Akinyami**
Cybersecurity student | SOC & Blue Team | Network Security
- GitHub: [Precious01-tech](https://github.com/Precious01-tech)
- LinkedIn: [Kehinde Precious Akinyami](https://www.linkedin.com/in/kehinde-precious-akinyami-5015133a2)
