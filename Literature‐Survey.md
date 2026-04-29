# Literature Survey & Related Work

## Summary of Research & Articles
During the development of GraminGuard, several approaches to healthcare data security were reviewed:
1. **Lightweight Cryptography for IoT and Healthcare:** Research highlights the need for encryption algorithms that do not overburden low-resource devices typically found in rural setups.
2. **Telemedicine Security Protocols:** Studies emphasize that traditional symmetric encryption alone poses key-distribution risks, whereas pure asymmetric encryption is too slow for large medical files.
3. **Role-Based Access Control (RBAC) in E-Health:** Literature supports strict access controls to ensure only the assigned specialist can view specific patient records.

## Existing Tools / Technologies
* **Generic Messaging Apps (e.g., WhatsApp, Telegram):** Often used in rural areas due to convenience, but lack compliance with medical data privacy laws and don't offer structured record-keeping.
* **Enterprise Hospital Information Systems (HIS):** Highly secure but incredibly expensive, complex, and require high-bandwidth infrastructure, making them unsuitable for remote rural clinics.

## Comparison Table

| Feature | Generic Messaging | Enterprise HIS | GraminGuard |
| :--- | :--- | :--- | :--- |
| **Data Privacy (HIPAA/Data Laws)** | Low | High | High |
| **Bandwidth Requirement** | Low | High | Low |
| **Cost** | Free/Low | Very High | Open Source / Low |
| **Structured Medical Records** | No | Yes | Yes |