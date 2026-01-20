# Task 4: Password Security & Authentication Analysis

## Objective
To analyze password security by generating hashes and performing controlled
password cracking experiments using Kali Linux.

## Tools Used
- Hashcat
- John the Ripper
- RockYou wordlist
- Kali Linux

## Hashing vs Encryption
Hashing is a one-way process used to store passwords securely.
Encryption is reversible and used to protect data confidentiality.

## Attacks Performed
- Dictionary attack on MD5 and SHA-1 hashes
- Brute force attack (short demo)

## Observations
- Weak passwords like "admin" and "password123" were cracked easily.
- Strong passwords resisted cracking.
- MD5 and SHA-1 are insecure for password storage.
- bcrypt hashes are significantly stronger.

## MFA Importance
Multi-Factor Authentication adds an extra security layer even if passwords
are compromised.

## Conclusion
This task demonstrates the importance of using strong passwords,
modern hashing algorithms, and additional authentication factors
to protect systems from unauthorized access.
