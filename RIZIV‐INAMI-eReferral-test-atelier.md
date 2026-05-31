## Target Groups
* **Home Nursing Care (HNC)**: GP, Nurse
* **Radiology** : Radiology business features become available in ACC after the FHIR-A-THON

## Technical Tests (Individual or M2M Authentication) – HNC & Radiology
### **UHMEP API – FHIR**
1. Basic token verification
2. IAM Connect token exchange
3. Pseudonymization using the “blinded pseudonymization” service

➡ More details are in the updated [Integration Guide, Chapter 8](https://www.ehealth.fgov.be/ehealthplatform/file/cc73d96153bbd5448a56f19d925d05b1379c7f21/27cc221f85ac04d45e9f37c843cf8adbb0dbbf8b/uhmep-ereferral-integration-guide.pdf)

### **Web Components**
1. Basic token verification
2. IAM Connect token exchange

➡ All details are in the [Integration Guide](https://www.ehealth.fgov.be/ehealthplatform/file/cc73d96153bbd5448a56f19d925d05b1379c7f21/27cc221f85ac04d45e9f37c843cf8adbb0dbbf8b/uhmep-ereferral-integration-guide.pdf)

## Functional Tests (Individual Authentication Only – HNC)
M2M business features will be available in ACC after the FHIR-A-THON.
### **API – FHIR**
1. As **Prescriber**: [see test cases here](https://docs.google.com/document/d/1_tQ2sKYIQ3d0OEVXi_xzYuclpqK7oYlj/edit?usp=sharing&ouid=100416226047887446841&rtpof=true&sd=true)
     > Create a Digital Referral Prescription

     > Consult a Digital Referral Prescription

2. As **Caregiver**: [see test cases here](https://docs.google.com/document/d/1rgeZZDmQ-WWiZkdreLkysE5g0aLCtBtP/edit?usp=sharing&ouid=100416226047887446841&rtpof=true&sd=true)
     > Consult a Digital Referral Prescription

     > Assign a Digital Referral Prescription

### **Web Components – Prescriber & Caregiver**:
0. [See test cases here](https://docs.google.com/document/d/1mVsmlCNjZ_85wvXsvtjxUbB5fxT0SHrA/edit?usp=sharing&ouid=100416226047887446841&rtpof=true&sd=true)
     > Create a Digital Referral Prescription

     > Consult a Digital Referral Prescription

     > View list of Digital Referral Prescriptions
