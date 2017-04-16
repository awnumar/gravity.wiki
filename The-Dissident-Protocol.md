### 1  Cryptographic Primitives

#### 1.1  Hashing

For general hashing purposes, `BLAKE2b()` is used with an output size of 32 bytes.

#### 1.2  Key Derivation

The KDF that is used is `Scrypt()`, with an output size of 64 bytes.

The `N`, `r`, and `p` are user-set, but have a default value of `2^18`, `16`, and `1`, respectively. The amount of memory that this uses is `128 bytes × N × r`, which in our case is approximately 0.5 GB.

#### 1.3  Encryption

The `XSalsa20()` stream cipher is used for encryption, with a `Poly1305()` MAC for authenticity and integrity.
