# Challenges & Limitations

## Problems Faced During Development
* **Implementing Hybrid Encryption:** Integrating both symmetric and asymmetric cryptography seamlessly without causing noticeable lag in the user experience required significant optimization.
* **Database Design:** Structuring the PostgreSQL database to securely store encrypted keys alongside encrypted payloads while maintaining query efficiency.
* **Environment Setup:** Ensuring consistent execution environments across different team members' machines, which was resolved by utilizing Docker containerization.

## Limitations of the System
* **Connectivity Dependency:** While optimized for low bandwidth, the system still requires a stable minimum internet connection to transmit the encrypted payloads to the central server.
* **Key Management Overhead:** The security relies heavily on the secure generation, storage, and distribution of private/public key pairs for the medical staff.