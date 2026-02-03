# 🔐 Enterprise Application Access Governance Lab (OIDC + Groups + Conditional Access)
**Platform:** Microsoft Entra ID  
**Focus:** Group-based authorization • OIDC SSO • Conditional Access • Token validation with jwt.ms

<img width="1536" height="1024" alt="ChatGPT Image Feb 3, 2026 at 12_08_28 AM" src="https://github.com/user-attachments/assets/fd39ec8a-3e45-427e-adf2-726ce8cddb46" />

---

## 📘 Project Overview

This lab demonstrates how **enterprise IAM teams control access to applications**, not just users.

An enterprise app named **ENT-RBAC-Portal** was created and protected using:

- Security group assignment (RBAC)
- OpenID Connect (OIDC) Single Sign-On
- Conditional Access (MFA enforcement)
- Token validation using **jwt.ms**

The result proves how **authentication**, **authorization**, and **application protection** work together in Microsoft Entra ID.

---

## 🎯 Objectives

- Create an Enterprise OIDC application
- Restrict access using Security Groups
- Enforce MFA only when accessing the app
- Validate access using Entra Sign-in Logs
- Decode and inspect the ID token using jwt.ms

---

## 🧱 PHASE 0 — Users and Groups (RBAC Foundation)

### Users created
- `Felipe-HR-User`
- `Felipe-Finance-User`
- `Felipe-IT-Admin`

### Security Groups created
- `ENT-HR-Users`
- `ENT-Finance-Users`
- `ENT-IT-Admins`

Each user was added to their respective group.

📸 Screenshots:

![Image 2-2-26 at 23 05](https://github.com/user-attachments/assets/644b82ef-7900-446d-83b8-234467633506)

![Image 2-2-26 at 23 07](https://github.com/user-attachments/assets/914fe02f-1032-43f6-a983-b0046bdf936a)

---

## 🧩 PHASE 1 — App Registration (OIDC Setup)

**Path:** Entra → Identity → Applications → App registrations → New registration

| Setting | Value |
|---|---|
| Name | ENT-RBAC-Portal |
| Redirect URI | https://jwt.ms |
| ID Tokens | Enabled (Authentication page) |

A client secret was created and OIDC configuration was completed.

📸 Screenshots:

![Image 2-2-26 at 23 13](https://github.com/user-attachments/assets/4e4d23a7-c396-453f-8609-48831844b539)

![Image 2-2-26 at 23 19](https://github.com/user-attachments/assets/3abffb0f-2504-40be-a486-e7f559601821)

![Image 2-2-26 at 23 19](https://github.com/user-attachments/assets/eacbdea7-13e5-4936-9a62-0f4314c68e45)

![Image 2-2-26 at 23 22](https://github.com/user-attachments/assets/dba5e06d-1342-4445-8f2a-4696390bbcb1)

---

## 🏢 PHASE 2 — Enterprise Application + Assignment Required

**Path:** Entra → Enterprise Applications → ENT-RBAC-Portal

- **Assignment required = Yes**
- Groups assigned to the app:
  - ENT-HR-Users
  - ENT-Finance-Users
  - ENT-IT-Admins

📸 Screenshots:

![Image 2-2-26 at 23 23](https://github.com/user-attachments/assets/a1ecc4a5-10a8-4564-9595-178df945ba84)

![Image 2-2-26 at 23 24](https://github.com/user-attachments/assets/ca1d04d8-163b-481d-af86-ba69c9e13589)

![Image 2-2-26 at 23 26](https://github.com/user-attachments/assets/5c3c316d-e76b-4f64-b14c-ddbb49ce0fb7)

---

## 🛡️ PHASE 3 — Conditional Access for the Application

**Policy Name:** `CA – ENT-RBAC-Portal – Require MFA`

| Setting | Value |
|---|---|
| Users | All users |
| Target | ENT-RBAC-Portal |
| Grant | Require MFA |

This ensures MFA is only triggered when accessing this app.

📸 Screenshots:

![Image 2-2-26 at 23 28](https://github.com/user-attachments/assets/51de72d5-d474-4676-a55b-6893488362b0)

![Image 2-2-26 at 23 29](https://github.com/user-attachments/assets/9da7ff63-d90a-49ff-be90-1498cc333935)

---

## 🔗 PHASE 4 — OIDC Authorization Flow (Correct Launch Method)

Instead of launching jwt.ms directly, the app was tested using the OIDC authorize URL:

https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/authorize?
client_id=<CLIENT_ID>
&response_type=id_token
&redirect_uri=https%3A%2F%2Fjwt.ms
&response_mode=fragment
&scope=openid%20profile%20email
&nonce=12345
&state=12345

This forces:
- Entra authentication
- Conditional Access enforcement
- Group assignment check
- Redirect to jwt.ms with ID token

![Image 2-2-26 at 23 34](https://github.com/user-attachments/assets/784f3ce2-ce2a-4660-994b-f7d385e3a841)

![Image 2-2-26 at 23 35](https://github.com/user-attachments/assets/ca84c97e-8069-408f-b77c-694277b93efa)

![Image 2-2-26 at 23 56](https://github.com/user-attachments/assets/e14adc82-5df6-4a41-b1e8-28798a4ed42d)

![Image 2-2-26 at 23 56](https://github.com/user-attachments/assets/4f63c351-6733-4545-8429-06d7ce30e77f)

![Image 2-2-26 at 23 58](https://github.com/user-attachments/assets/bc00f305-6c0c-4478-ac04-b64c3cf02afd)

---

## ✅ PHASE 5 — Validation with jwt.ms (Token Proof)

After admin consent was granted, the user successfully authenticated and jwt.ms displayed the decoded ID token.

From the token, we validated:

- `aud` → Application (client) ID
- `iss` → Entra tenant
- `name` / `upn` → Authenticated user
- Successful OIDC token issuance

📸 Screenshot:

![Image 2-3-26 at 00 02](https://github.com/user-attachments/assets/dda8c7de-06ac-48d4-8a47-0aa55258b2f4)

---

## 📊 PHASE 6 — Sign-in Logs Proof

**Path:** Entra → Monitoring → Sign-in logs

From the sign-in event we verified:

- Conditional Access policy applied
- MFA method used
- Application = ENT-RBAC-Portal

📸 Screenshot:

![Image 2-3-26 at 00 04](https://github.com/user-attachments/assets/9ff997cd-28c0-4a9a-9b5b-d73605aa2b72)

![Image 2-3-26 at 00 05](https://github.com/user-attachments/assets/9ba46b16-f3db-48ce-9ef0-45755e5e65b9)

---

## 🧠 What This Lab Proves

This project demonstrates the complete enterprise IAM flow:

> Group-Based Authorization → OIDC SSO → Conditional Access → Token Validation

This is how organizations protect access to internal applications using Microsoft Entra ID.
