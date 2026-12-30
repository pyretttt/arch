[[computer-networking-top-down-approach-9th.pdf#page=659&selection=4,1,6,2|note on URLs. In]]
# Cryptography
***
[[network-security-private-3rd.pdf#page=189&selection=24,0,40,1|In mod n arithmetic, why does x have a multiplicative inverse if and only if x is relatively prime to n?]]



## 4-6-Homework
***
1. [[network-security-private-3rd.pdf#page=123&selection=54,0,73,19|In our example mode Randomized ECB (see Figure 4-4), suppose that a bit of one of the ciphertext blocks, say ci, is flipped (intentionally or unintentionally). What will that do to the decrypted message? Suppose a bit of an r i is flipped? What would that do to the decrypted message? Suppose the ciphertext were being transmitted as a stream of octets, and one octet was lost (and the receiver was not notified that an octet was lost)? What would that do to the decrypted message?]]

- It will result in arbitrary $m_{i}$ block, other blocks won't be affected $r_{i}$ will stay the same. 
- If one bit of $r_{i}$ is flipped one bit of $m_{i}$ will be wrong
- If one octets is lost, then decryption payload shifts by 8 bits. All consequent blocks will be decrypted incorrectly. 

1. [[network-security-private-3rd.pdf#page=124&selection=9,0,13,18|In CBC mode, suppose one bit of ciphertext is flipped. What will that do to the decrypted message? Suppose the ciphertext were being transmitted as a stream of octets, and one octet was lost (without the receiver being notified that an octet was lost)? What would that do to the decrypted message? Suppose an entire block was lost. What would that do to the decrypted message?]]

- If $c_{i}$ is flipped then $m_{i}$ will be arbitrary and $m_{i + 1}$ will contain one bit flipped
- If one octet is lost, then every consequent block will be decrypted incorrectly
- If entire block is lost then block after the lost one receives incorrect random number instead of $r_{i}$ it will receive $r_{i - 1}$. The random vector that was not used during encryption, so that decryption of this one block will fail. So that $m_{i + 1}$ is garbled all the other are fine.

1. [[network-security-private-3rd.pdf#page=124&selection=16,0,22,88|Consider the following alternative method of encrypting a message. To encrypt a message, use the algorithm for CBC decryption with an implicit IV of zero. To decrypt a message, use the algorithm for CBC encryption with an implicit IV of zero. Would this work? (“Working” means that decrypt reverses the encrypt operation.) What are the security implications of this, if any, as contrasted with the “normal” CBC? Hints: How many ciphertext blocks change if you change one block of message in normal CBC compared to our proposed CBC variant? If there are repeated blocks of plaintext, are there detectable patterns in the ciphertext?]]

- Will this even work? Let's check
$Enc(m_{i}) = D(m_{i}) \otimes m_{i - 1}$ And $Dec(c_{i}) = E(c_{i} \otimes m_{i - 1})$ then we have

$$\begin{align}
Dec(Enc(m_{i})) = E(D(m_{i}) \otimes m_{i -1} \otimes m_{i - 1}) \\
= E(D(m_{i})) = m_{i}
\end{align}$$
So yes it will work

- How many ciphertext blocks change if you change one block of message in normal CBC compared to proposed CBC variant

If we change one block of message in normal CBC all consequent blocks will be changed

In proposed variant only one changed block and one consequent block will be changed

- If there's a 3 repeated blocks only first one will be encrypted meaningfully, the other two will be the same. So some information leaks.

4. [[network-security-private-3rd.pdf#page=124&selection=25,0,33,35|Suppose you know that the employee database is encrypted using randomized ECB (see §4.2.2.1), and suppose you know that your salary is in plaintext block m7 , that you have access to the ciphertext, and you know the syntax of the plaintext. How can you modify the ciphertext to increase your salary?]]

As soon as $Enc(m_{7}, r_{7}) = E(m_{7} \otimes r_{7})$ and decryption is $Dec(c_{7}, r_{7}) = D(c_{7}) \otimes r_{7}$ where $D(c_{7}) = m_{7} \otimes r_{7}$. So that if encryption keeps initial $r_{7}$, but decryption uses altered $r_{7}'$ we have $Dec(c_{7}, r_{7}') = D(c_{7}) \otimes r_{7}' = m_{7} \otimes r_{7} \otimes r_{7}'$. Then by changing $r_{7}'$ we can get predictable result for encryption.

5. [[network-security-private-3rd.pdf#page=124&selection=36,0,37,88|Why is it possible to decrypt, in parallel, blocks of ciphertext that were encrypted using CBC mode, but it is not possible to encrypt, in parallel, blocks of plaintext with CBC mode?]]

- It's possible to decrypt in parallel because the input of the decryption function does not depend on previous calculations - $Dec(c_{i}) = D(c_{i}) \otimes c_{i - 1}$ where $c_{0} = IV$. All the inputs are ready at the start of decryption
- It's not possible to encrypt CBC mode in parallel because encryption function depends on calculations of the previous block - $Enc(m_{i}) = E(m_{i} \otimes c_{i - 1})$, with $c_{0} = IV$ i.e. we don't know $c_{i - 1}$ for all blocks.

6. [[network-security-private-3rd.pdf#page=124&selection=40,0,47,29|Suppose a message is encrypted with CTR mode, and you know that plaintext block m7 contains your salary. Suppose you have access to the ciphertext. How can you modify the ciphertext to increase your salary?]]

- To Decrypt with Counter mode we do two things: (1) extract encrypted $IV$ as $K(IV + 6, K) = c_{7} \otimes m_{7}$ and thereof $m_{7} = c_{7} \otimes E(IV + 6, K)$. Once we know the $m_{7}$ is $XOR$ between $c_{7}$ and $E(IV + 6, K)$ - we can change $c_{7}$ in predictable way to obtain arbitrary $m_{7}'$

7. [[network-security-private-3rd.pdf#page=124&selection=50,0,51,13|In CBC mode, suppose you reused the same IV for two messages. What are the security implications?]]

- Sending same IV leaks data about repetitive information which rarely changes. For example once something changes eavesdropper - can say that something really changed. Changing $IV$ each time guarantees that even the same plaintext will be different each time

8. [[network-security-private-3rd.pdf#page=124&selection=54,0,60,75|Suppose you wanted to decrypt only block n of a file that was encrypted with CBC mode (and you knew the key with which the file was encrypted). Which blocks of the encrypted file would you need to read? What cryptographic operations would you need to do?]]

- To decrypt only block $n$ of file with known secret key, I would also need block encrypted block $n - 1$. Required operation is $m_{n} = D(c_{n}, K) \otimes c_{n - 1}$ where $c_{0} = IV$

9. [[network-security-private-3rd.pdf#page=124&selection=63,0,75,1|How does ⊕ing K1 into the final block in CMAC prevent the attack described in section §4.3.1.1 CBC Forgery Attack?]]

> Because any intermediate value for instance tag of $m_{1}|m_{2}|m_{3}$, won't be the same value that is XORed from the same prefix in $(m_{1}|m_{2}|m_{3})|m_{4}|m_{5}|m_{6}$. So that tag of $CMAC(CMAC(m_{1} | m_{2} | m_{3}) \otimes m_{4}|m_{5}|m_{6})$ won't be equal to $CMAC(m_{1}|m_{2}|m_{3}|m_{4}|m_{5}|m_{6})$


10. [[network-security-private-3rd.pdf#page=124&selection=76,4,103,24|For each scenario, compare the number of AES operations required in XTS versus XEX: a) Encrypting an n-block plaintext that is an integral number of blocks. b) Encrypting an n-block plaintext that is not an integral number of blocks. c) Decrypting an n-block ciphertext. d) Decrypting only block n. (Two questions: if the ciphertext is an integral number of blocks, or if it isn’t.) e) Decrypting only block n−1. (Two questions: if the ciphertext is an integral number of blocks, or if it isn’t.)]]

- (a) Encrypting an $n$ - block plaintext that is an integral number of blocks

$n + 1$ one for $IV$ encryption and $n$ for $n$ blocks

- (b) Encrypting an $n$ - block plaintext that is not an integral number of blocks

XEX do not support partial blocks, XTS $n + 1$

- (c) Decrypt \(n\) full blocks (c-2) Decrypt \(n\) blocks, last partial

$n + 1$ for both algorithms if blocks are full. XEX do not support partial blocks, XTS $n + 1$ if blocks are partial

- (d) Decrypt only block $n - 1$

2 operation one for $IV$ and one for block. If last is partial XTS requires 3 operations 

- (e) Decrypt only block \(n-1\)

2 operation one for $IV$ and one for block. If last is partial XTS requires 3 operations 

- (f) Decrypt only block \(n-2\), all full

Two operations if blocks are full, not supported for XEX if blocks are partial

11. [[network-security-private-3rd.pdf#page=125&selection=19,4,20,18|How can you do an XTS-like trick with CBC mode encryption (and decryption) so as to be length-preserving?]]

Encrypt:

```
m4   |m5|     |
|        |  /
XOR    XOR /  
|    /   |/
E   /   /E 
|  /   / |
 -----   c4
|  |  | / 
 ----- / 
   \  /  
    \/
   / \
 c4    c5
```

Decrypt:
```
c4       c5
|        |
D   |     |  |  
|   /     |
XOR       D
|         |
|m5| |   XOR <---- c3
   \   / 
	\ / 
     /\
    /  \
  m4    m5
```

12. [[network-security-private-3rd.pdf#page=125&selection=21,4,57,1|What message could you forge (see section §4.3.1.1 CBC Forgery Attack) if you saw two messages with CBC-MACs—one that consisted of m1|m2 with CBC-MAC x1, and another that consisted of m1|m2|m3|m4 with CBC-MAC x2?]]

`CBCMAC(m1|m2) = x1` then we can forge like that `m1|m2|(m1 XOR x1)|m2|m3|m4` will also result in `x2`

13. [[network-security-private-3rd.pdf#page=125&selection=58,4,136,5|With CBC-MAC, it is possible to create a message that has all but one block chosen by the user and has any chosen CBC-MAC value, provided that one block somewhere in the message is constrained by the computation rather than chosen by the user. Show how you can construct a message that has CBC-MAC equal to 0, where you want particular values for m1 , m2, m3, m4 , m6 , m7 , m8 , and you don’t care what value is in m5 . You can do this with any key, so let’s say you are constrained to use key=K, and let’s say you are using AES-128. What does m5 need to be so that the message m1|m2|m3|m4|m5|m6|m7|m8 will have CBC-MAC equal to 0?]]

**Setup.** CBC-MAC with IV = 0 and key K:

- c0 = 0
- ci = E_K(m_i ⊕ c_{i-1}) for i = 1..8
- MAC = c8

**Goal:** c8 = 0, with m1, m2, m3, m4, m6, m7, m8 chosen freely and m5 forced.

**Idea:** Work forward from the start and backward from the end, then make the two meet at block 5. The forward direction needs only encryption. The backward direction uses decryption, which is fine because we know K.

**Step 1: forward from the start.** Compute

- c1 = E_K(m1)
- c2 = E_K(m2 ⊕ c1)
- c3 = E_K(m3 ⊕ c2)
- c4 = E_K(m4 ⊕ c3)

c4 depends only on m1..m4, so it is known.

**Step 2: backward from the end.** We need c8 = 0, so

- c8 = 0 = E_K(m8 ⊕ c7), so c7 = D_K(0) ⊕ m8
- c7 = E_K(m7 ⊕ c6), so c6 = D_K(c7) ⊕ m7
- c6 = E_K(m6 ⊕ c5), so c5 = D_K(c6) ⊕ m6

So c5 is determined by m6, m7, m8 and K:

c5 = D_K( D_K( D_K(0) ⊕ m8 ) ⊕ m7 ) ⊕ m6

**Step 3: solve for m5.** We need c5 = E_K(m5 ⊕ c4). Therefore

m5 ⊕ c4 = D_K(c5), so m5 = D_K(c5) ⊕ c4

**Final formula**

m5 = c4 ⊕ D_K( D_K( D_K( D_K(0) ⊕ m8 ) ⊕ m7 ) ⊕ m6 ⊕ 0 ) ...

Written cleanly, with the intermediate values:

- c4 = E_K(m4 ⊕ E_K(m3 ⊕ E_K(m2 ⊕ E_K(m1))))
- c5 = D_K( D_K( D_K(0) ⊕ m8 ) ⊕ m7 ) ⊕ m6
- **m5 = D_K(c5) ⊕ c4**

**Verification.** With this m5, E_K(m5 ⊕ c4) = E_K(D_K(c5)) = c5. Then c6 = E_K(m6 ⊕ c5) = E_K(D_K(c6)) = c6 as constructed. Similarly c7 follows, and c8 = E_K(m8 ⊕ c7) = E_K(D_K(0)) = 0. So the MAC is 0.

## 5.10-Homework
***
1. [[network-security-private-3rd.pdf#page=153&selection=16,0,39,53|Draw the Merkle tree associated with a file containing eight data blocks (b1 ,b2 ,…,b8). Which items do you need to know in order to verify that b3 has not been modified? If you need to modify b3 , which items in the Merkle tree need to be modified?]]

```
          b12345678
     b1234          b5678
  b12     b34     b56     b78
b1   b2  b3  b4  b5  b6  b7  b8
```

$b_{12}, b_{5678}$ and $b_{4}$ then we compute $b_{34}$ and $b_{1234}$ and compute root. 

To modify $b_{3}$ we need to update $b_{34}, b_{1234}, b_{12345678}$

2. [[network-security-private-3rd.pdf#page=153&selection=42,0,44,32|Suppose Alice and Bob want to play Rock Paper Scissors Lizard Spock]]

The same as bit commitment, Alice picks some number $R$ which $R \space mod \space 5 = n$, where $n$ is her pick. Then it sends $hash(R)$ to Bob, Bob reveals his choice. Then Alice sends him an $R$ and he verifies what Alice chosen.

Alternative she can encrypt her choice with secret key and send ciphertext to Bob. Bob then reveals his choice and Alice sends secret key to him to decrypt her choice. It is very unlikely that Alice will be able to pick such keys that decrypt to different choice of 5 variants.

3. [[network-security-private-3rd.pdf#page=153&selection=52,0,53,5|Why do SHA-1 and SHA-2 require padding for messages that are already a multiple of 512 bits?]]

They require padding even for messages with integral blocks. Because they embed message length it's not possible to abuse Merkle-Damgard structure. 

Then if attacker finds intermediate hash, then it won't be able to chain it to the other hashes, as soon as length of message will differ.

4. [[network-security-private-3rd.pdf#page=153&selection=56,0,63,91|Open-ended project: Implement one or more of the hash algorithms and test how “random” the output appears. For example, test the percentage of 1 bits in the output or test how many bits of output change with minor changes in the input. Also, design various simplifications of the hash functions (such as reducing the number of rounds) and see how these change things.]]

md5 hash change by one bit:

```
msg: [1100010], hash: 92eb5ffee6ae2fec3ad71c777531578f
msg: [1100011], hash: 4a8a08f09d37b73795649038408b5f33
```

all bits are changed

5. [[network-security-private-3rd.pdf#page=153&selection=66,0,67,15|What are the minimal and maximal amounts of padding that would be required in each of the hash functions?]]

md4, md5, sha1 and sha2 all have the same padding schema. 

Maximum padding is equal to blocksize + 64 bits. If blocksize is 512 then 576 bits are padded.

Sha2-512 has maximum padding equal to 1152 bits.

Sha3 has padding equal to $r + 3$, where $r$ is twice as long as hash size.

6. [[network-security-private-3rd.pdf#page=153&selection=70,0,106,78|In section §5.7.1, we stated that without a length field and if the attacker can choose the IV, “any message of the form M|X will have the same hash as M|M|X or M|M|M|X”. Assume a hash that follows the Davies-Meyer construction (Figure 5-5) and that the attacker can choose the IV. Explain why the attacker can find an IV and a block M such that repeating M will result in collisions. For example, what does the IV need to be? What will the output of the encrypt function be? What will be the input of the second encrypt function be?]]


If $E(IV, M) = 0$ than we start over again after each step _(each step hidden state will be just $IV$)_. And $M|M|\dots|X$ will be equal to $M|X$. So that $IV$ must be equal to 
$$\begin{align}
IV = D(0, M)
\end{align}$$
So that if $E(M, IV)  = 0$ then $H_{0} = E(M, IV) \o\times IV = IV$ and we start over again.

Attacker can find such $IV$ because it knows message, and can choose _(by definition of problem)_ an $IV$. 

Input of the second _(third and so on)_ encryption function will be $IV$.

7. [[network-security-private-3rd.pdf#page=154&selection=10,0,24,6|Assume a secure 128-bit hash function and a 128-bit value d. Suppose you want to find a message that has a hash equal to d. Given that there are many more 2000-bit messages that map to a particular 128-bit hash than 1000-bit messages, would you theoretically have to test fewer 2000-bit messages to find one that has a hash of d than if you were to test 1000-bit messages?]]

For 2000-bit messages there're $2^{1872}$ messages that expected to be mapped to hash of $d$. For 1000-bit messages there're $2^{872}$ messages that mapped to hash of $d$.

In fact the same number of tests in average is required to find collision. For example if we try to find collision in both cases we expect to find collision in one of $2^{128}$ messages.

8. [[network-security-private-3rd.pdf#page=154&selection=27,0,32,31|For you statistics fans, calculate the mean and standard deviation of the number of 1 bits in a randomly chosen 256-bit number.]]

Let $p = 0.5$ then
$$\begin{align}
E(X) = 128 \\
Var(X) = 64 \\
\sigma(X) = 8
\end{align}$$

9. [[network-security-private-3rd.pdf#page=154&selection=35,0,76,38|For purposes of this exercise, we will define random as having all elements equally likely to be chosen. So a function that selects a 100-bit number will be random if every 100-bit number is equally likely to be chosen. Using this definition, if we look at the function x+ y, then the output will be random if at least one of x and y is random. For instance, y can always be 51, and yet the output will be random if x is random. For the following functions, find sufficient conditions for x, y, and z under which the output will be random:]]

- $\sim x$ - X must be random
- $x \otimes y$ - x or y must be random
- $x \cup y$ - x and y both must be random. Or one random and other is $0$
- $x \cap y$ - x and y both must be random. Or one random while the other is $1$
- $Ch(x, y, z) = (x \cap y) \cup (-x \cap z)$ 
x can be fixed, y and z must be random
- $Maj(x, y, z) = (x \cap y) \cup (y \cap z) \cup (z \cap x)$ -
x random, y = 1, and z = 0 or any other combination
- $Parity(x, y, z) = x \otimes y \otimes z$ - at least one random
- $y \otimes (x \cup -z)$ - y must be random or $x \cup -z$ random and $y$ fixed.

10. [[network-security-private-3rd.pdf#page=154&selection=187,4,227,82|Prove that the function (x∧y)⊕ (x∧z) ⊕(y∧z) and the function (x∧y)∨ (x∧z) ∨(y∧ z) are equivalent. (Sorry—this isn’t too relevant to cryptography, but we’d stumbled on two different versions of the majority function in different documentation, and we had to think about it for a bit to realize they were the same. We figured you should have the same fun.)]]

It's clear from vien diagram $z \cap x$ disjoint with XOR of first and second term.

11. [[network-security-private-3rd.pdf#page=154&selection=228,6,233,59|§5.4.10 Computing a MAC with a Hash, we describe the append attack and listed the algorithms MD4, MD5, SHA-1, SHA2-256, and SHA2-512 as being vulnerable to this attack. Why aren’t SHA2-224 and SHA2-384 vulnerable to this attack?]]

Yes Md4, Md5, SHA-1, SHA-256 and SHA2-512 are vulnerable to extension attack, because they follow Merkle Damagard structure. So we can extend hash of $H(0, M | Padding | Length)$ to any other $H(Hash(M | Padding | Length), X | Padding | Length)$ so this hash is vulnerable to length extension attack, despite containing length field.

Sha-224 and SHA-384 are not vulnerable to this attack because their hidden state is large than hash output so attacker can't just initialize internal state with hash output. It needs to guess internal state for SHA2-224: internal state is 256 bits and output hash is 224 bits, for SHA2-384: internal state is 512 bits and output 384 bits

12. [[network-security-private-3rd.pdf#page=154&selection=234,4,243,45|Show how to compute a preimage of a hash in a modified form of SHA-3, where there are no c-bits. In other words, assume r=1600 and c=0, but otherwise, the algorithm is the same.]]

Consider two block message
$$\begin{align}
r_{2} = f(M_{1} \otimes r_{1}) \\
H = f(M_{2} \otimes r_{2})
\end{align}$$
where $r_{1} = 0$, then we have
$$\begin{align}
M_{2} = f^{-1}(H) \otimes r_{2} \\
= f^{-1}(H) \otimes f(M_{1})
\end{align}$$
We don't know $M_{2}$ and we don't know $f(M_{1})$. Let us choose arbitrary $f(M_{1}) = \hat{r}^{2}$ than we know $M_{2}$ and $M_{1} = f^{-1}({\hat{r}^2})$.

So despite being able to find exact preimage we build preimage that just have the same hash.

By induction it can be shown to work with more than two blocks.

13. [[network-security-private-3rd.pdf#page=154&selection=244,4,247,1|Show how in SHA-3 the work factor for finding a preimage is dependent on the size of c.]]
$c$ part of the 1600 bit state. The attacker can fore the $r$ portions to match by choosing blocks cleverly, but the $c$ portion evolves only through the permutation $f$. To make two different inputs collide in the way that breaks the hash, they have to find a collision in the hidden $c$ bits, which is a birthday type search costing about $2^{c/2}$.

We can choose the block last message block we would like, but we still need to find corresponding $c$ part. 

**You only have to match capacity.** Since you control the rate part by choosing the next block, if two prefixes give states with equal capacity but different rate, you pick the next block of one message to XOR away the rate difference. Both states then become identical. So the capacity is the only “hidden” part you need to line up, and only once, not at every step.

14. [[network-security-private-3rd.pdf#page=154&selection=248,4,264,70|Suppose Alice and Bob share a key KAB , and Alice uses, as a MAC for message M to Bob, SHA-3(M|KAB ). Would this be vulnerable to the append attack discussed in §5.4.10?]]

As soon as SHA-3 Uses only part of the final state as the hash itself, it's not possible to use append attack:

|Variant|Output d|Capacity c|Rate r|
|---|---|---|---|
|SHA3-224|224|448|1152|
|SHA3-256|256|512|1088|
|SHA3-384|384|768|832|
|SHA3-512|512|1024|576|
- **SHA3-256:** the attacker sees 256 bits. The other 832 rate bits and all 512 capacity bits are unknown.
- **SHA3-512:** the attacker sees 512 of the 576 rate bits. The missing 64 rate bits could be guessed (2^64), but the 1024 capacity bits are still unknown.

15. [[network-security-private-3rd.pdf#page=154&selection=265,4,272,91|In §5.8.1 SHA-1 Internal Encryption Algorithm, we mention three bitwise operations, ⊕, majority, and selection. Write the truth table for these three functions assuming the three inputs are each one bit long. Now what would the output be if the inputs a, b, and c are 32 bits long, in these cases: • Each of a, b, c is all 0s • Each of a, b, c is all 1s • a, b, and c are random numbers (meaning that for each of them, about half the bits are 0) What is the probability of 0 versus 1 in a specified bit of the output under each of these functions]]


| Input | XOR | MAJORITY | SELECTION |
| ----- | --- | -------- | --------- |
| 000   | 0   | 0        | 0         |
| 001   | 1   | 0        | 0         |
| 010   | 1   | 0        | 1         |
| 011   | 0   | 1        | 1         |
| 100   | 1   | 0        | 0         |
| 101   | 0   | 1        | 1         |
| 110   | 0   | 1        | 0         |
| 111   | 1   | 1        | 1         |


| function  | 0s  | 1s  | random                            |
| --------- | --- | --- | --------------------------------- |
| XOR       | 0   | 1   | P(x = 1) = 1/2 <br>P(x = 0) = 1/2 |
| MAJORITY  | 0   | 1   | 1/2                               |
| SELECTION | 0   | 1   | P(x = 1) = 1/2<br>P(x = 0) = 1/2  |
