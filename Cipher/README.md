# CipherLab — Classical Cipher Visualization

## Project overview
CipherLab is a browser-based educational project that demonstrates three classical encryption algorithms:
- Affine Cipher
- 2×2 Hill Cipher
- Playfair Cipher

## Technologies
- HTML5
- CSS3
- JavaScript
- Bootstrap 5 (CDN)

## How to run
1. Extract `ClassicalCipher_Project.zip`.
2. Open the `index.html` file in a modern web browser.
3. Choose a cipher, enter a message and key, select Encryption or Decryption, then click **Run cipher**.

An internet connection is needed to load Bootstrap from its CDN. The core cipher logic runs in the browser.

## Algorithm notes
### Affine
Encryption: `E(x) = (a × x + b) mod 26`
Decryption: `D(y) = a⁻¹ × (y − b) mod 26`
The value of `a` must have a multiplicative inverse modulo 26.

### Hill (2×2)
Letters are mapped A=0 through Z=25. The input is processed in pairs using matrix multiplication modulo 26. The determinant of the key matrix must be relatively prime to 26. An X is appended to an odd-length input.

### Playfair
The keyword creates a 5×5 grid. I and J share a cell. Text is processed in pairs and transformed according to the same-row, same-column or rectangle rule. Repeated letters in a pair are separated with a filler.

## Limitations
These classical algorithms are for learning cryptography concepts only. They are not suitable for protecting real-world confidential information. Playfair decryption does not automatically remove filler letters, and Hill decryption does not automatically remove an X added as padding.
