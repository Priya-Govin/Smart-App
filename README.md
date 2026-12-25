# CalmVisit

CalmVisit is a read-only SMART on FHIR app that shows a patient's name, birth date and recorded conditions on one calm screen, to help autistic children and their caregivers prepare for dental visits. It uses synthetic data only.

- **App:** https://priya-govin.github.io/Smart-App/launch.html
- **Code:** https://github.com/Priya-Govin/Smart-App

## How to launch
1. Open the app link above.
2. Choose a synthetic patient and approve read-only access.
3. The page shows the patient's name, birth date and recorded conditions.

## 1. Working app and purpose
- **Users:** autistic children, their caregivers and dental teams.
- **Problem:** dense patient records can add stress before a visit.
- **Changes from the starter app:** calm styling, plain-English birth date, launch button, condition list and clear empty-state wording.

## 2. FHIR data
| Resource | Request | Shown as |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Name and birth date |
| Condition | `GET Condition?patient={id}` | Condition and clinical status |

The patient's ID links the two, so only that patient's conditions are requested.

## 3. SMART workflow
- **Launch:** patient standalone launch (`launch/patient`)
- **Sandbox:** `https://launch.smarthealthit.org/v/r4/fhir` (used when the launcher supplies no server)
- **Client ID:** `calmvisit-public-client` (public, no secret)
- **Scopes:** `launch/patient openid fhirUser patient/Patient.read patient/Condition.read`
- **Redirect URI:** https://priya-govin.github.io/Smart-App/index.html
- **Library:** `fhirclient` 3.0.0 handles authorization and the token exchange

## 4. Accurate information
- Missing name or birth date shows "Not listed".
- An empty condition list does not mean the patient has no conditions.
- The app gives no diagnosis, treatment or emergency advice.
- Includes two labeled local sample child profiles (not from the FHIR server) for dental visit demos.

## 5. Responsible development
- Synthetic data only. Do not use with real patients.
- No passwords, client secrets or tokens in the repository.
- Prototype: it cannot edit records or confirm they are complete.
- AI tools helped draft the code and documentation.

## 6. Kill the Clipboard
Not included in this version. Sharing by SMART Health Link QR code is possible future work.

## Diagram
```mermaid
sequenceDiagram
    actor User as Patient or caregiver
    participant App as CalmVisit
    participant Auth as SMART sign-in
    participant FHIR as FHIR server
    User->>App: Open launch.html
    App->>Auth: Request authorization
    User->>Auth: Pick patient and approve
    Auth-->>App: Authorization code
    App->>Auth: Exchange code for token
    Auth-->>App: Token and patient ID
    App->>FHIR: Get Patient and Condition
    FHIR-->>App: Records
    App-->>User: Show visit card
