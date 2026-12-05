# Dhrubotara Diagnostics — Two-Tier PKI

## Project Overview

This project implements a two-tier Public Key Infrastructure (PKI) for Dhrubotara Diagnostics.

The system is designed to establish a secure certificate-based environment using a Root Certificate Authority (Root CA) and an Intermediate/Issuing Certificate Authority (Issuing CA).

## Project Objectives

- Design and implement a two-tier PKI architecture.
- Establish a secure Root CA and Issuing CA.
- Manage certificate issuance, validation, renewal, and revocation.
- Implement secure communication using TLS/mTLS.
- Protect diagnostic reports using digital signatures.
- Investigate relevant security threats and attack scenarios.

## Repository Structure

| Directory | Purpose |
|---|---|
| `architecture/` | PKI architecture and design documents |
| `branches/` | Branch-related documentation |
| `docs/` | Project documentation |
| `evidence/` | Screenshots and implementation evidence |
| `root-ca/` | Root Certificate Authority |
| `issuing-ca/` | Issuing Certificate Authority |
| `public-pki/` | Public certificates and certificate chains |
| `server/` | Server-side implementation |
| `report-signer/` | Diagnostic report signing |
| `portal/` | User-facing portal |
| `relay/` | Communication relay |
| `tests/` | Test cases and validation |
| `resources/` | Supporting resources |
| `scripts/` | Automation scripts |
| `report/` | Final project report |

## Technology Stack

_To be updated as implementation progresses._

## Team Members

_Add team member names and responsibilities here._

## Project Status

Initial repository structure created. Implementation is in progress.

## Security Notice

**Never commit private keys, CA passphrases, credentials, tokens, or other sensitive information to this repository.**