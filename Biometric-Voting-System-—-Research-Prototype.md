Sprint 0 – Foundation

Biometric Voting MVP (Research Prototype)

Sprint Duration: Jan 13 – Jan 15
Sprint Owner: Product Manager / Developer (Self)
Status: ✅ Completed & Deployed

📌 Sprint Objective

The goal of Sprint 0 was to lay a strong technical and architectural foundation for the Biometric Voting MVP.

Instead of jumping directly into biometrics or UI, this sprint focused on answering one core question:

Can we build and deploy a secure, verifiable backend that future voting actions can trust?

This sprint intentionally prioritized correctness, integrity, and deployability over feature richness.

🎯 What We Set Out to Achieve

By the end of Sprint 0, the system should:

Run as a production-style backend service

Maintain a tamper-evident hash chain

Support basic voter registration

Be deployed on cloud infrastructure

Expose APIs via Swagger for demo and validation

✅ What Was Delivered
1. Backend Application (Flask)

Modular Flask backend with clean separation of:

Configuration

Database models

Routes

Services

API-first design (no frontend dependency)

2. Hash Chain Prototype

Implemented a blockchain-inspired hash chain

Includes:

Genesis block (auto-created)

Deterministic SHA-256 hashing

Chain integrity verification

Purpose:

Provide tamper detection

Act as the audit backbone for votes in later sprints

3. Voter Registration API

/api/register

Accepts Aadhaar + phone (hashed, not stored raw)

Generates a unique EPIC ID

Automatically appends a new block to the hash chain

4. Chain Verification API

/api/chain_status

Returns:

Chain length

Valid / invalid status

Used as a system health + integrity check

5. Swagger API Documentation

Available at /apidocs

Allows:

Live API testing

Examiner-friendly demos

Backend validation even if frontend fails

6. Cloud Deployment

Backend successfully deployed on a managed cloud platform

Uses:

Gunicorn (production WSGI server)

Managed PostgreSQL

Confirms:

App is not “just local”

Real-world deployability

🧪 Validation & Evidence

The following endpoints were tested successfully:

GET /api/chain_status

Returned { length: 1, valid: true } (genesis block)

POST /api/register

Generated EPIC ID

Increased chain length

Swagger UI loaded and functional

This confirms:

Database initialization works

Hash chain is consistent

API lifecycle is stable

🚧 Constraints & Design Decisions
Research Prototype Disclaimer

This system is explicitly a research prototype, not a production election system.

Key constraints acknowledged:

Aadhaar validation is mocked

Biometrics are abstracted

Legal and regulatory compliance is out of scope

This framing is intentional and transparent.

API-First Architecture

No root (/) homepage was implemented

Backend exposes only APIs

Frontend will be developed independently in later sprints

This mirrors real-world system design.

💡 Key Learnings (PM Perspective)

Deployment-first thinking matters
Catching deployment issues early avoided major risks later.

Integrity > Features
A working hash chain is more valuable than multiple half-built features.

Swagger is a powerful communication tool
It bridges the gap between technical implementation and stakeholder understanding.

Free-tier cloud platforms are sufficient for MVP validation
The focus should be on portability, not “lifetime free hosting”.