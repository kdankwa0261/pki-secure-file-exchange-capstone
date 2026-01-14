# PKI Secure File Exchange Capstone

## Project Overview
This project implements a complete Public Key Infrastructure to enable secure file exchange with confidentiality, integrity, authenticity, and replay attack protection in compliance with NIST standards.

# Architecture Diagram - PKI Secure File Exchange

        ┌──────────────────────────────────────┐
        │           Fedora Linux Root CA         │
        │   RSA 4096 Root Key + CA Certificate   │
        │   Certificate Database and CRL         │
        └───────────────┬──────────────────────┘
                        │
                Certificate Signing
                        │
        ┌───────────────▼──────────────────────┐
        │          Sender System (Ronald)        │
        │  RSA 3072 Signing + Encryption Keys    │
        │  AES-256-CTR File Encryption           │
        │  Digital Signatures + Manifest         │
        └───────────────┬──────────────────────┘
                        │
           Encrypted File + Wrapped AES Key
                        │
        ┌───────────────▼──────────────────────┐
        │        Recipient System (Stephane)    │
        │  CRL Validation and Certificate Check │
        │  AES Key Unwrapping (RSA-OAEP)         │
        │  Signature Verification + Decryption  │
        └──────────────────────────────────────┘

        CRL Distribution:
        ┌──────────────────────────────────────┐
        │      HTTP CRL Server (Windows VM)     │
        │     team8805.crl.pem published        │
        └──────────────────────────────────────┘


## Environment and Architecture
- Fedora Linux Root Certificate Authority
- Windows client systems for sender and recipient
- HTTP-based CRL distribution point
- OpenSSL-based cryptographic operations

## Security Objectives
- Establish a trusted root of trust
- Enforce certificate lifecycle management
- Secure file confidentiality and integrity
- Prevent replay attacks
- Ensure cryptographic compliance

## Tools and Technologies
- OpenSSL
- RSA 4096 and 3072
- AES-256-CTR
- SHA-256
- RSA-OAEP
- Python HTTP server
- Fedora Linux, Windows

## Key Tasks Performed
- Created root CA structure and database
- Generated and signed root and end-entity certificates
- Implemented certificate revocation and CRL publishing
- Encrypted files using AES-256-CTR
- Wrapped session keys using RSA-OAEP
- Digitally signed files and manifests
- Verified certificates using CRL checks
- Implemented replay attack detection using transaction IDs

## Validation and Testing
- Verified valid certificate acceptance
- Confirmed revoked certificate rejection
- Tested untrusted certificate rejection
- Demonstrated replay attack detection and prevention

## Outcomes and Lessons Learned
- Built a standards-compliant PKI from scratch
- Enforced cryptographic separation of duties
- Demonstrated secure key transport and trust validation
- Validated real-world cryptographic attack scenarios

## Skills Demonstrated
- Public Key Infrastructure
- Cryptography implementation
- Certificate lifecycle management
- Secure file exchange
- NIST compliance
