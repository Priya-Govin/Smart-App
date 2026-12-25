markdown
# CalmVisit

A patient-facing SMART on FHIR web app that displays a quiet, read-only visit readiness card for dental and school health care teams. Informed by special education (SPED) accessibility practices and mental health informatics, it runs as static files on GitHub Pages against the SMART Health IT R4 sandbox using synthetic patient records only.

- **App:** `https://github.io`
- **Repository:** `https://github.com`

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://github.io` |
| Sandbox | SMART Health IT R4 sandbox (`https://smarthealthit.org`) |
| Launch mode | Patient standalone launch (`launch/patient`) |
| Settings to enter | None required when opening `launch.html` directly (or in the launcher, enter Client ID `calmvisit-public-client`, Redirect URI `https://github.io`, and scopes listed below) |

### Steps

1. Open `https://github.io` (or launch it from the SMART Health IT Launcher with **Patient Standalone Launch** selected).
2. Choose any synthetic patient on the sandbox sign-in screen and select **Login**.
3. On the authorization prompt, review the requested read-only permissions and select **Approve**.
4. The browser redirects to `index.html`. Success: the page shows the **CalmVisit** heading, hides the **Launch with SMART Sandbox** button, and fills **Patient Information** (`Name` and plain-English `Birth date`).
5. Review **Recorded Conditions** below the patient card to confirm the active patient's condition labels and clinical statuses load.

## Requirement 1: Working app and clear purpose

**Who it is for:** Patients, caregivers, dental teams, and school health staff supporting neurodivergent or anxious individuals before a visit. **Problem:** Standard patient portals often show dense lists and raw ISO dates that raise stress before an appointment. **What the user can do:**

- Confirm whose record is open under **Patient Information** with a plain-English birth date (such as `July 16, 2002` instead of `2002-07-16`).
- Read a calm, low-clutter list of recorded conditions and clinical statuses under **Recorded Conditions**.

**Changes from the starter app:** Added muted low-contrast styling, plain-English date formatting (`formatDate()`), a direct **Launch with SMART Sandbox** button when `index.html` is opened standalone, `Condition` retrieval scoped to `patient.id`, and careful empty-state wording.

## Requirement 2: FHIR data retrieval and use

Sandbox: SMART Health IT R4 sandbox (`https://smarthealthit.org`, synthetic data only).

| Resource | Requests (all `GET`) | Used for |
| --- | --- | --- |
| `Patient` | `Patient/{id}` (via `client.patient.read()`) | Populates `Name` and formatted `Birth date` in **Patient Information** |
| `Condition` | `Condition?patient={id}` (via `client.request(...)`) | Lists each condition label and `clinicalStatus` in **Recorded Conditions** |

**How the resources relate:** `index.html` reads the authorized `Patient` resource first, then passes `patient.id` into `Condition?patient=${patient.id}` so only conditions belonging to the selected patient are displayed.

## Requirement 3: SMART workflow and settings

Library: `fhir-client.js` loaded from jsDelivr (`https://jsdelivr.net`).

| Component | In this app |
| --- | --- |
| Launch type | Standalone patient launch started from `launch.html` using `launch/patient`, so one synthetic patient is chosen during sign-in. |
| FHIR server base URL (`iss`) | Reads `iss` from the query string when started from the launcher, or defaults to `https://smarthealthit.org`. `fhir-client.js` discovers `{iss}/.well-known/smart-configuration` to locate authorization and token endpoints. |
| Client ID | `calmvisit-public-client` identifies this public browser app to the authorization server. It is public, not a client secret or bearer access token; PKCE protects the code exchange instead. |
| Scopes | `launch/patient` requests patient context; `openid` and `fhirUser` identify the user; `patient/Patient.read` and `patient/Condition.read` allow read-only access to the active patient's demographics and conditions. The server may grant fewer scopes than requested. |
| Redirect URI | `new URL("./index.html", window.location.href).href` (`https://github.io`), matching the registered callback URL where authorization codes are returned. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`, saves `state` and PKCE parameters in `sessionStorage`, and redirects to the authorization server. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`, validates `state`, exchanges the authorization code and PKCE `code_verifier` for an access token, and attaches the bearer token to FHIR requests. |

## Requirement 4: Accurate and understandable information

- Missing name or birth date values show `"Not listed"`, and unnamed conditions show `"Unnamed condition"`.
- When zero condition entries return, the list displays `"No condition records returned from the sandbox (does not confirm absence of conditions)."` so missing data is never misread as confirming no conditions exist.
- If `index.html` is opened directly without launching first, the `.catch()` handler keeps the **Launch with SMART Sandbox** button visible with prompt text instead of failing silently.
- Limitations shown on the page: `"Informational snapshot only. Does not provide diagnoses, treatment advice, or emergency guidance."`

## Requirement 5: Responsible development

- **Synthetic data:** Connects only to the SMART Health IT R4 sandbox with synthetic records; must not be used with real patient data.
- **Secret protection:** Public client with zero passwords, client secrets, or hardcoded tokens in the repository. Temporary access tokens live only in the browser tab's `sessionStorage` (managed by `fhir-client.js`) and are not shown in the demo recording.
- **Limitations:** Read-only educational prototype; cannot edit records or confirm completeness across outside clinics. AI tools assisted with code and documentation drafting, reviewed and tested by the author.

## Requirement 6: "Kill the Clipboard" feature

Not applicable in this submitted build. CalmVisit focuses on read-only pre-visit review; IPS bundling and SMART Health Link QR sharing are planned future work.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts standalone patient authorization with `FHIR.oauth2.authorize()` |
| `index.html` | Redirect target, CalmVisit visit readiness UI, and `Patient` / `Condition` requests |
| `README.md` | Launch instructions, requirement explanations, and sequence diagram |

## Diagram

```mermaid
sequenceDiagram
    actor User as Patient / Caregiver
    participant Launch as launch.html
    participant Index as index.html (CalmVisit)
    participant Auth as SMART Auth & Token Server
    participant FHIR as SMART R4 FHIR Server

    User->>Launch: Open launch.html (optional iss parameter)
    Launch->>Auth: Discover .well-known/smart-configuration
    Launch->>Auth: Redirect with clientId, scopes, redirectUri, state & PKCE
    User->>Auth: Select synthetic patient & approve read-only scopes
    Auth-->>Index: Redirect with authorization code & state
    Index->>Auth: Exchange code + PKCE code_verifier for access token
    Auth-->>Index: Access token & patient context
    Index->>FHIR: GET Patient/{id} and Condition?patient={id}
    FHIR-->>Index: FHIR JSON responses
    Index-->>User: Render Patient Information & Recorded Conditions cards
```
