Sprint 1 – Core Authentication

Biometric Voting MVP (Research Prototype)

Sprint Duration: Jan 16 – Jan 19
Sprint Owner: Product Manager / Developer (Self)
Status: 🟡 In Progress / ✅ Completed (update status as appropriate)

📌 Sprint Objective

The objective of Sprint 1 is to design and implement a secure voter authentication flow that establishes user legitimacy before issuing a voter identity (EPIC).

This sprint intentionally avoids real Aadhaar or SMS integrations and instead focuses on:

Correct authentication flow, security principles, and system integrity.

Sprint 1 answers a critical question for the overall system:

How do we ensure that only an authenticated voter can proceed further in the voting lifecycle?

🎯 Scope of This Sprint

Sprint 1 covers Core Authentication only.
It does not include biometrics or voting.

In Scope

Aadhaar format validation (mocked)

OTP-based verification

Secure OTP lifecycle management

API-first, Swagger-testable flows

Out of Scope (Explicit)

Real Aadhaar verification

SMS gateway integration

Frontend UI

Biometrics or voting logic

🔐 Authentication Flow (High Level)
Aadhaar + Phone
   ↓
Format Validation (Mocked)
   ↓
OTP Generated (2 min expiry)
   ↓
OTP Verified (Single-use)
   ↓
Authentication Success


This flow mirrors real-world systems while remaining legally and academically safe.

🧩 Key Features Implemented
1. Aadhaar Validation (Mocked)

Accepts only 12-digit numeric values

Rejects invalid formats immediately

Ensures early input hygiene

PM Rationale:
We validate structure, not identity, to focus on system behavior rather than external dependencies.

2. OTP Generation

6-digit numeric OTP

Valid for 2 minutes

OTP is:

Hashed using SHA-256

Stored securely

Never persisted in plaintext

OTP is single-use only

For demo purposes, the OTP is returned in the API response.

3. OTP Verification

Verifies only the latest unused OTP

Rejects:

Expired OTPs

Reused OTPs

Incorrect OTPs

Marks OTP as “used” after success

This enforces possession-based authentication.

🗄️ Data Model Additions
OTP Session Table

A dedicated table was introduced to manage OTP lifecycle, including:

Hashed phone number

Hashed OTP

Expiry timestamp

Usage state

This ensures:

Clear auditability

Secure handling

Clean separation from voter data

🔌 API Endpoints (Sprint 1)
Request OTP

POST /api/auth/request-otp

Input

{
  "aadhaar": "123456789012",
  "phone": "9999999999"
}


Response (Demo Mode)

{
  "message": "OTP generated",
  "otp": "123456"
}

Verify OTP

POST /api/auth/verify-otp

Input

{
  "phone": "9999999999",
  "otp": "123456"
}


Response

{
  "verified": true
}


All endpoints are fully testable via Swagger UI.

🧪 Validation & Testing

Sprint 1 functionality was validated using:

Swagger API documentation

Manual negative testing:

Invalid Aadhaar

Expired OTP

Reused OTP

Incorrect OTP

This ensures correctness under common failure scenarios.

🚧 Constraints & Assumptions

OTP delivery is mocked (no SMS gateway)

Aadhaar validation is structural, not authoritative

Security design prioritizes:

Hashing

Expiry

One-time usage

These constraints are intentional and documented.

💡 Key Learnings [text](url)

Authentication is a flow, not a feature
Designing the lifecycle mattered more than generating OTPs.

Explicit non-goals reduce risk
Clearly documenting what is mocked prevents misinterpretation.

Swagger accelerates demos and reviews
API visibility simplified testing and explanation.