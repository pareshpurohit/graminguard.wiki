# Methodology & Working

## Step-by-Step Working of the System
1. **Data Ingestion:** Rural healthcare worker inputs patient data and medical files into the GraminGuard interface.
2. **Local Encryption:** The system applies a hybrid encryption model (using a fast symmetric key for the data, and an asymmetric key to encrypt the symmetric key).
3. **Secure Transmission:** The encrypted payload is transmitted via FastAPI endpoints to the central server.
4. **Data Storage:** Encrypted data is securely stored, with metadata logged in PostgreSQL.
5. **Decryption & Access:** The authorized specialist retrieves the file, authenticates, and their private key decrypts the payload for viewing.

## Algorithms Used
* **Hybrid Encryption Approach:** (e.g., AES for fast data encryption, RSA/ECC for secure key exchange).

