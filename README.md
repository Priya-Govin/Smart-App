# CalmVisit

CalmVisit is a patient-facing, read-only SMART on FHIR app that shows a patient's name, plain-English birth date, and recorded conditions on one calm screen to help autistic children, caregivers, and dental teams prepare for dental visits. It runs as static files on GitHub Pages and uses synthetic data only.

* **App:** https://priya-govin.github.io/Smart-App/launch.html
* **Repository:** https://github.com/Priya-Govin/Smart-App

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://priya-govin.github.io/Smart-App/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed: `launch.html` builds the sandbox URL automatically when no launcher supplies `iss`. |
| Launch mode | Patient standalone launch (`launch/patient`) |
| Settings to enter | None. Public configuration (`clientId`: `my_web_app`, scopes, and `redirectUri`) is already set in `launch.html` (see Requirement 3). |

### Steps

1. Open `https://priya-govin.github.io/Smart-App/launch.html`.
2. Click the launch button to start standalone sign-in on the SMART Health IT R4 sandbox.
3. Choose a synthetic patient and approve read-only access.
4. The browser returns to `https://priya-govin.github.io/Smart-App/index.html`.
5. **What a successful launch shows:** CalmVisit displays the calm dental-visit card with the patient's name, plain-English birth date, and recorded conditions with clinical status (or clear empty-state wording).
6. Optional demo check: switch to either of the two labeled local sample child profiles (marked as local demo data, not from the FHIR server) to preview dental-visit examples.

## Requirement 1: Working app and clear purpose

* **Who it is for:** Autistic children, their caregivers, and dental teams preparing for an appointment.
* **Problem:** Dense patient records can add stress and sensory overload before a dental visit.
* **What the user can do:** Review a single calm dental-visit card with the patient's name, plain-English birth date, and recorded conditions with clinical status, or preview two labeled local sample child profiles.
* **Changes from the starter app:** Replaced default starter output with a calm dental-visit card summary view combining `Patient` and `Condition` data, low-clutter styling, a plain-English birth date format, a dedicated launch button, clear empty-state wording, and two labeled local sample child profiles for dental-visit demos.

## Requirement 2: FHIR data retrieval and use

Sandbox: `https://smarthealthit.org` (SMART Health IT R4 sandbox, synthetic data).

| Resource | Request (all `GET`) | Used for |
| --- | --- | --- |
| `Patient` | `GET Patient/{id}` | Name and plain-English birth date on the dental-visit card |
| `Condition` | `GET Condition?patient={id}` | Recorded condition names and clinical status |

**How the resources relate:** The authorized patient's `id` links both requests, so CalmVisit only queries `Condition` resources belonging to that selected patient.

**Code:** In `index.html`, the app requests `Patient` and `Condition` for the authorized patient and maps each response into the visit card fields.

## Requirement 3: SMART workflow and settings

Library: `fhirclient` `3.0.1` (`https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`).

| Component | In this app |
| --- | --- |
| Launch type | Patient standalone launch (`launch/patient`), started when the user opens `launch.html`. |
| FHIR server base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{base64url(launchOptions)}/fhir` when the launcher supplies no server (`?iss=`). `fhirclient` discovers the authorization and token endpoints from `{iss}/.well-known/smart-configuration`. |
| Client ID | `my_web_app`. It identifies the app to the authorization server. It is public, not a client secret, and differs from an access token (which is a temporary credential issued after sign-in). |
| Scopes | `launch/patient` requests a patient context; `openid` and `fhirUser` identify the signed-in user; `patient/Patient.read` and `patient/Condition.read` allow read-only access to the selected patient's demographics and conditions. The server may grant fewer scopes than requested, and requests outside granted scopes fail. |
| Redirect URI | `https://priya-govin.github.io/Smart-App/index.html` (resolved dynamically via `new URL("./index.html", window.location.href).href`). The authorization server returns the browser here with the authorization code; it must match the registered redirect URI so authorization codes are only sent to this app. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize(...)` with `clientId`, `scope`, `redirectUri`, and `iss`, discovers SMART endpoints, saves session state in the browser, and redirects the browser to the authorization endpoint. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`, validates state, exchanges the authorization code for an access token, and returns a client that attaches the bearer token to authorized FHIR requests. |

## Requirement 4: Accurate and understandable information

* Missing name or birth date displays `Not listed`.
* An empty condition list does not mean the patient has no conditions; it only means no condition records were returned.
* CalmVisit provides no diagnosis, treatment, or emergency advice.
* Two local sample child profiles are explicitly labeled as local demo profiles and not data from the FHIR server.
* Data is shown as recorded in the sandbox and is not clinically verified.

## Requirement 5: Responsible development

* **Synthetic data:** Uses synthetic data only. Do not use with real patients.
* **Secret protection:** No passwords, client secrets, or access tokens are stored in this public repository. Tokens stay in browser session storage managed by `fhirclient` during the session and are not shown in the demo recording.
* **Limitations:** Prototype and read-only (cannot create, edit, or delete records, and cannot confirm a record is complete). AI tools helped draft the code and documentation.

## Requirement 6: "Kill the Clipboard" feature

Requirement 6: Not applicable. CalmVisit does not include an IPS summary, SMART Health Link, or QR-code sharing in this version (possible future work).

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient standalone SMART sign-in |
| `index.html` | Redirect target and calm dental-visit card view |
| `health.html` | Static hosting check |
| `.nojekyll` | Serves static files directly on GitHub Pages |

## Diagram

```mermaid
sequenceDiagram
    actor User as Patient or caregiver
    participant App as CalmVisit
    participant Auth as SMART sign-in
    participant FHIR as FHIR server

    User->>App: Open launch.html
    App->>Auth: Request authorization (FHIR.oauth2.authorize)
    Auth-->>User: Show synthetic patient picker
    User->>Auth: Pick patient and approve read-only access
    Auth-->>App: Redirect to index.html with authorization code
    App->>Auth: Exchange code for access token (FHIR.oauth2.ready)
    Auth-->>App: Access token and patient ID
    App->>FHIR: GET Patient/{id} and GET Condition?patient={id}
    FHIR-->>App: Synthetic Patient and Condition records
    App-->>User: Show calm dental-visit card
```
