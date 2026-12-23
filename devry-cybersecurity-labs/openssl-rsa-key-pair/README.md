# Using OpenSSL to Create an RSA Public/Private Key Pair

**Course:** Ethical Hacking  
**Activity:** Module 6 - Activity 3  
**Portfolio category:** Cryptography and data protection

## Lab objective

This coursework activity introduced the use of OpenSSL to generate an RSA private key, derive a matching public key, and inspect the resulting key material.

## Tool

- **OpenSSL:** A widely used toolkit for cryptographic operations, including key generation and certificate-related tasks.

## Concepts covered

- Asymmetric cryptography.
- RSA public and private key pairs.
- The different roles of public and private keys.
- Protecting private-key material.
- The relationship between cryptography and secure communications.

## Security significance

Public-key cryptography supports security mechanisms such as authentication, key exchange, and digital signatures. The private key must remain confidential; exposure can undermine the security properties that depend on it.

## Defensive takeaways

- Protect private keys with restrictive file permissions and secure storage.
- Do not publish or share private-key files.
- Use approved key sizes and algorithms based on current organizational guidance.
- Rotate or revoke keys when compromise is suspected.
- Keep cryptographic software maintained.

## Reflection

The lab helped connect the concepts of public-key encryption to the actual structure of key pairs. It reinforced the importance of protecting private keys and understanding how cryptographic keys support secure communications.

## Evidence and scope

The academic portfolio lists a screenshot attachment for this activity. No private key material is included in this repository.
