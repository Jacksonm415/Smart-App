# My Medication Reminder App

**Developed by Mildred Jackson**  
Master of Health Informatics (MHI)  
Norfolk State University | Class of 2026

HL7 Break the Code | Fall 2026 Credential Project

## Application Overview

My Medication Reminder App is a patient-facing SMART on FHIR application designed to support medication management, medication adherence, patient safety, and patient engagement. The application retrieves synthetic patient information from the SMART Health IT FHIR R4 sandbox and presents prescription records through an organized, user-friendly dashboard.

I developed this application to address the challenges patients may experience when managing multiple medications, understanding prescription information, and remembering medication schedules.

As a graduate of the Master of Health Informatics program at Norfolk State University, I wanted to apply my knowledge of healthcare technology and interoperability to the development of a patient-centered application.

This application is an educational prototype and is not intended for clinical use or real patient information.

- **Live Application:** https://jacksonm415.github.io/Smart-App/launch.html
- **GitHub Repository:** https://github.com/Jacksonm415/Smart-App
- **Health Check:** https://jacksonm415.github.io/Smart-App/health.html

## Launch Instructions

| Item | Configuration |
|---|---|
| Starting URL | https://jacksonm415.github.io/Smart-App/launch.html |
| Sandbox | SMART Health IT FHIR R4 Sandbox |
| Launch mode | Patient standalone |
| Client ID | my_web_app |
| Test patient | Bret Abdul Hayes |
| Hosting platform | GitHub Pages |
| Additional configuration | None required for the default launch |

### Steps to Launch and Test the Application

1. Open the live application link.
2. Allow the application to redirect to the SMART Health IT sandbox.
3. Select Bret Abdul Hayes from the patient dropdown menu.
4. Use the demonstration password provided by the sandbox.
5. Click Login.
6. Review the requested permissions and click Approve.
7. Confirm that the My Medication Reminder App dashboard appears.
8. Review the active prescriptions and prescription history.
9. Under an eligible active prescription, select a demonstration reminder time and check the confirmation box.
10. Click Set Reminder.
11. Verify that the reminder counter updates.
12. Click Mark as Taken and verify that the taken counter updates.
13. Click Undo Taken Status to reverse the recorded status.
14. Expand Prescription History and Additional Health Information to review other available records.

For testing purposes, selecting a reminder time that has already passed should display a due-reminder message. The selected time is for demonstration only and is not a recommended medication schedule.

If the sandbox is slow to redirect, reopen the launch page and try again. A private browser window may also help when switching between synthetic patients.

## Requirement 1: Working App and Clear Purpose

### Intended Users

The intended audience is patients who need an accessible way to review their medication information and manage personal medication reminders.

### Problem Addressed

Managing multiple prescriptions can be challenging, particularly when patients have different medication schedules or difficulty remembering whether they have taken a medication.

My application demonstrates how health information technology can support medication adherence by organizing prescription information and providing interactive reminder and tracking features.

### Improvements Beyond the Starter Application

The original SMART Patient App displayed a basic patient summary and medication list.

I customized the starter application by adding:

- A patient-centered medication dashboard.
- Individual medication cards.
- Prescription status and prescription dates.
- Available medication instructions.
- Separation of active prescriptions from other prescription records.
- Collapsible prescription history.
- Patient-selected medication reminder times.
- In-app due-reminder messages.
- Mark as Taken and Undo Taken Status functionality.
- Dynamic medication tracking counters.
- Safeguards for completed and identified as-needed prescriptions.
- Improved missing-information and error handling.
- A responsive dashboard with readable dates and color-coded statuses.
- Collapsible additional health information.
- A professional application header and developer information.

I retained the original SMART authorization and SMART Health Link functionality.

The medication reminder and tracking features are meaningful additions beyond the original starter application.

## Requirement 2: FHIR Data Retrieval and Use

The application connects to the SMART Health IT FHIR R4 sandbox and retrieves information associated with the selected synthetic patient.

### FHIR Resources

| Resource | Example Request | Application Use |
|---|---|---|
| Patient | GET Patient/{id} | Patient demographics |
| MedicationRequest | GET MedicationRequest?patient={id}&_count=20 | Prescription records and medication instructions |
| Condition | GET Condition?patient={id}&_count=20 | Medical conditions |
| AllergyIntolerance | GET AllergyIntolerance?patient={id}&_count=20 | Allergies and intolerances |
| Immunization | GET Immunization?patient={id}&_count=20 | Immunization history |
| Observation | GET Observation?patient={id}&_count=20 | Clinical results and measurements |

### How the Application Retrieves Data

After authorization, the application obtains the selected patient identifier from `client.patient.id`.

The `loadSummary()` function retrieves the Patient resource and requests the additional clinical resources.

The `search()` function uses `client.request()` to send patient-specific FHIR requests. It extracts the resources from the returned FHIR Bundle.

The `buildMedicationDashboard()` function uses the retrieved MedicationRequest resources to create individual prescription cards.

The `initializeReminders()` function separates active prescriptions from other records and adds reminder controls where appropriate for the demonstration.

The medication information displayed includes:

- Medication name or available medication reference display.
- Prescription status.
- Prescription date.
- Available dosage instruction text.

Reminder times and taken status are created locally within the application. They are not retrieved from or written back to the FHIR server.

The application requests 20 records per clinical resource search and does not implement pagination. Therefore, the displayed information may not represent the patient's complete health record.

## Requirement 3: SMART Workflow and Settings

The application uses the SMART on FHIR JavaScript client library, `fhirclient` version 3.0.1.

### SMART Configuration

| Component | Application Configuration |
|---|---|
| Launch type | Patient standalone |
| Launch page | launch.html |
| FHIR version | R4 |
| FHIR server | SMART Health IT sandbox |
| Client ID | my_web_app |
| Client type | Public client |
| Redirect URI | https://jacksonm415.github.io/Smart-App/index.html |
| Authorization function | FHIR.oauth2.authorize() |
| Authorization completion | FHIR.oauth2.ready() |

### FHIR Server Base URL (iss)

The sandbox FHIR server URL is generated in `launch.html` using encoded standalone launch configuration options.

The resulting default FHIR server URL is:

https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir

The SMART client library uses the FHIR server configuration to discover the authorization and token endpoints.

### Requested SMART Scopes

| Scope | Purpose |
|---|---|
| launch/patient | Requests patient selection and patient context |
| openid | Requests OpenID Connect authentication |
| fhirUser | Requests information identifying the authenticated user |
| patient/Patient.read | Read patient demographics |
| patient/MedicationRequest.read | Read prescription records |
| patient/Condition.read | Read medical conditions |
| patient/AllergyIntolerance.read | Read allergy information |
| patient/Immunization.read | Read immunization records |
| patient/Observation.read | Read clinical observations |

The clinical resource scopes request patient-specific read access. The application does not request permission to create, update, or delete FHIR clinical records.

### Starting Authorization

The `FHIR.oauth2.authorize()` function in `launch.html` initiates the authorization workflow using the client ID, requested scopes, redirect URI, and FHIR server URL.

The browser redirects the user to the SMART sandbox, where the user selects a synthetic patient and approves the requested permissions.

### Completing Authorization

After approval, the sandbox redirects the browser to `index.html`.

The `FHIR.oauth2.ready()` function completes the authorization process. The SMART client library handles the authorization code exchange and obtains the access token used for authorized FHIR requests.

The library supports Proof Key for Code Exchange (PKCE) and uses it by default when a compatible method is advertised by the authorization server.

The application does not manually implement the token exchange or PKCE.

### SMART Authorization Workflow

```mermaid
flowchart TD
    A[Patient opens launch.html] --> B[FHIR.oauth2.authorize]
    B --> C[Discover SMART authorization configuration]
    C --> D[SMART sandbox patient login]
    D --> E[Patient approves access]
    E --> F[Redirect to index.html]
    F --> G[FHIR.oauth2.ready]
    G --> H[Authorization code and access token exchange]
    H --> I[Authorized FHIR requests]
    I --> J[Retrieve patient and prescription records]
    J --> K[Display medication dashboard]
    K --> L[Set personal reminder]
    L --> M[Track self-reported taken status]
    K --> N[Optional SMART Health Link sharing]
```

## Requirement 4: Accurate and Understandable Information

The application presents medication information through clearly labeled prescription cards and dashboard counters.

Active prescriptions are displayed separately from completed prescriptions and other prescription records. Prescription dates are formatted to improve readability.

### Missing Information

The application displays messages such as:

- Medication name not recorded.
- Not recorded.
- Instructions: Not recorded as text.
- No active prescriptions among the retrieved records.
- No records displayed. Information may be incomplete or unavailable.

Missing dosage instruction text does not necessarily mean structured dosage information is absent from the FHIR resource.

An empty allergy section does not establish that the patient has no allergies.

### Medication Reminder Safeguards

Routine reminder controls are not offered for completed prescriptions, identified as-needed prescriptions, prescriptions with missing medication names, or records marked doNotPerform.

Users must select a reminder time and confirm that the schedule is appropriate for the demonstration.

The application does not independently validate medication frequency, calculate doses, recommend administration times, or check drug interactions.

Some active prescriptions may lack complete dosing instructions. For this reason, the reminder feature is restricted in intended use to an educational demonstration with synthetic data. It is not suitable for actual medication scheduling.

### Error Handling

I updated the original search function so that a failed clinical resource request is no longer silently converted into an empty list.

The updated function displays an error identifying the resource that could not be retrieved and instructs the user to sign in again.

A failed clinical resource request prevents the complete summary from loading rather than presenting incomplete retrieval as a successful result.

Normal data retrieval was successfully retested following this update. A deliberately simulated network request failure has not yet been verified.

## Requirement 5: Responsible Development

### Synthetic Patient Data

The application uses synthetic patient information from the SMART Health IT FHIR R4 sandbox.

No real patient records should be entered, retrieved, or shared through this educational application.

### Privacy and Security

The application uses SMART on FHIR authorization to obtain patient-specific read access.

The SMART client library manages authorization state and access tokens within the browser session. The application clears session storage when the user selects Sign out.

No access tokens, passwords, or private client secrets are intentionally included in the repository or submission materials.

The client ID is a public application identifier and is not a client secret.

The application is hosted in a public GitHub repository. Generated health sharing links and QR codes should not be published because they contain information needed to access the shared summary.

### Application Limitations

- The application is an educational prototype and is not intended for clinical use.
- Clinical data retrieval depends on the SMART sandbox.
- The application does not retrieve additional pages of search results.
- Prescription records may be incomplete or outdated.
- An active prescription status does not establish that a medication is currently being taken.
- Reminder times and taken status are temporary and reset when the application is reloaded or closed.
- Reminders display only while the application is open.
- The application supports one daily demonstration reminder per eligible prescription.
- The application does not send SMS, email, push notifications, or background alerts.
- Taken status is self-reported and is not clinical evidence of medication administration.
- The application does not update FHIR medication records.
- Structured dosage interpretation and drug interaction checking have not been implemented.
- Clinical validation, production security testing, and formal accessibility testing have not been completed.

### Future Improvements

Future development could include:

- Persistent and privacy-protected medication reminder storage.
- Multiple daily reminder times.
- Structured FHIR dosage and timing interpretation.
- More complete medication retrieval through pagination.
- Clinically validated medication safety safeguards.
- Medication interaction checking using a reliable clinical knowledge source.
- Background notification functionality.
- Additional accessibility and usability testing.
- More detailed medication adherence reporting.

## Requirement 6: Kill the Clipboard Feature

**Applicable: Yes**

My application is patient-facing and retains the International Patient Summary (IPS) and SMART Health Link sharing capabilities provided by the original HL7 starter application.

### How the Feature Works

1. The patient signs in and authorizes access to the synthetic health record.
2. The application retrieves patient-specific FHIR resources.
3. The patient selects Create health link.
4. The application assembles the retrieved information into a FHIR patient summary document.
5. The summary is encrypted in the browser.
6. The encrypted summary is uploaded to the public SMART Health Link demonstration service.
7. The application generates a sharing URL and QR code.
8. The recipient can open the link or scan the QR code to view the International Patient Summary.

### How This Reduces Repeated Data Entry

Electronic sharing allows patients to make existing health information available without repeatedly typing or manually transferring their medication history, clinical results, and other health information.

This demonstrates how interoperability can support patient engagement and reduce repeated information collection.

### Testing

I successfully generated a SMART Health Link and QR code using synthetic patient data.

I opened the shared information in an external viewer and verified that the International Patient Summary displayed patient demographics, medication records, prescription statuses, available dosage information, and laboratory results.

### Sharing Limitations

The shared summary contains retrieved clinical information. It does not include temporary reminder times or self-reported taken status.

The sharing service is a public demonstration service and must not be used with real patient data.

The successful viewer test demonstrates electronic sharing but does not establish formal IPS conformance or production readiness.

## Application Testing

| Test | Result |
|---|---|
| GitHub Pages deployment | Passed |
| SMART sandbox patient login | Passed |
| SMART authorization and approval | Passed |
| FHIR patient data retrieval | Passed |
| MedicationRequest retrieval | Passed |
| Active prescription filtering | Passed |
| Patient without retrieved active prescriptions | Passed |
| Set Reminder functionality | Passed |
| Due-reminder message | Passed |
| Mark as Taken functionality | Passed |
| Undo Taken Status functionality | Passed |
| Medication tracking counter updates | Passed |
| As-needed prescription safeguard | Passed |
| Expandable prescription history | Passed |
| SMART Health Link generation | Passed |
| External International Patient Summary viewer | Passed |
| Normal retrieval after error-handling update | Passed |
| Simulated network request failure | Not yet verified |

## Application Files

| File | Purpose |
|---|---|
| index.html | Application dashboard, authorization completion, FHIR retrieval, reminder controls, medication tracking, and patient summary sharing |
| launch.html | Initiates SMART standalone patient authorization |
| health.html | Verifies static website hosting |
| .nojekyll | Allows GitHub Pages to serve the application files directly |
| README.md | Application documentation, launch instructions, and credential requirements |

## Publishing Instructions

1. Open the GitHub repository.
2. Navigate to Settings and select Pages.
3. Select Deploy from a branch.
4. Select the main branch and root directory.
5. Save the configuration.
6. Verify successful deployment through GitHub Actions.
7. Open the application using launch.html.

## Technologies Used

- HTML
- CSS
- JavaScript
- HL7 FHIR R4
- SMART on FHIR
- OAuth 2.0
- SMART JavaScript Client Library
- International Patient Summary
- SMART Health Links
- QRCode.js
- JOSE encryption library
- GitHub Pages

## References

- HL7 International. FHIR Release 4.  
  https://hl7.org/fhir/R4/

- HL7 International. SMART App Launch Implementation Guide.  
  https://hl7.org/fhir/smart-app-launch/

- SMART Health IT. SMART on FHIR JavaScript Library.  
  https://docs.smarthealthit.org/client-js/

- HL7 International. International Patient Summary Implementation Guide.  
  https://hl7.org/fhir/uv/ips/

- HL7 International. SMART Health Links Specification.  
  https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html

- GitHub. GitHub Pages Documentation.  
  https://docs.github.com/en/pages

## Acknowledgments

This application was developed as part of the HL7 Break the Code Fall 2026 training program.

The project builds upon the SMART Patient App starter repository provided through the program. I used the starter application as the foundation for developing a customized medication management dashboard, reminder functionality, and medication tracking features, with AI-assisted coding and troubleshooting.

This project provided an opportunity to apply the knowledge and skills I acquired through my Master of Health Informatics program at Norfolk State University while expanding my practical experience with FHIR, SMART on FHIR, healthcare interoperability, and patient-centered application development.

## Developer

**Mildred Jackson, MHI**  
Norfolk State University  
Master of Health Informatics | December 2026

HL7 Break the Code | Fall 2026 Credential Project

Professional Interests: Health Informatics, Healthcare Interoperability, Patient Safety, Medication Adherence, and Patient-Centered Technology.
