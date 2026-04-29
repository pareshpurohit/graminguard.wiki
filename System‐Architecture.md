# System Architecture

![alt](url)

## Explanation of Architecture
GraminGuard follows a secure client-server architecture optimized for speed and security.

## Modules / Components Description
1. **Client Interface (Frontend):** The user-facing application where rural health workers upload patient data. It handles input validation before sending data to the server.
2. **API Gateway (FastAPI):** The core backend framework that routes requests, handles user authentication, and manages data flow. It is chosen for its asynchronous capabilities and high performance.
3. **Security Module (Hybrid Encryption):** * Generates a unique symmetric key (e.g., AES) for encrypting the actual patient data payload quickly.
    * Uses asymmetric encryption (e.g., RSA) to encrypt the symmetric key using the receiving doctor's public key.
4. **Database (PostgreSQL):** Stores the encrypted payloads, encrypted keys, user credentials, and role-based access metadata securely.