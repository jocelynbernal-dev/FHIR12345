# My Health Notes App

My Health Notes is a patient-facing SMART on FHIR web application that helps patients view selected information from their electronic health record and keep personal health notes in one convenient place. The patient signs in against the SMART Health IT R4 sandbox. After signing in through a compatible SMART on FHIR authorization server, patients can access the FHIR information made available to the application. The application builds an International Patient Summary from that record including patient information, health conditions, and care plans, and can create a SMART Health Link for it. 

**App** [My Health Notes](https://jocelynbernal-dev.github.io/MyHealthNotes/)
**Repository** [jocelynbernal-dev/MyHealthNotes](https://github.com/jocelynbernal-dev/MyHealthNotes)

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Main patient dashboard and OAuth redirect target. Shows an International Patient Summary, a notes section, and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |
| `My Health Notes Logo.png` | Application logo. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

# My Health Notes

**Your Health, Your Plan, Your Power.**

My Health Notes is a patient-facing SMART on FHIR web application designed to help patients access, understand, organize, and share selected information from their electronic health records. It also provides a convenient place for patients to write personal health notes to prepare for discussions with their healthcare team.

**Application:** [My Health Notes](https://jocelynbernal-dev.github.io/FHIR12345/)

---

## Requirement 1: Working App and Clear Purpose

### App Purpose

The purpose of My Health Notes is to provide patients with a clear, organized, and accessible view of selected health information from their electronic health records. The application brings patient information, medical problems and conditions, and care plans together in one dashboard. It also gives patients a dedicated space to keep personal health notes.

### Intended Users

The intended users are patients who want to better understand their health information, stay informed about their care, and prepare meaningful discussions with their healthcare team.

### Changes from the Starter App

The original starter application was expanded into a patient-facing health information dashboard with the following features:

- **Patient Information:** Displays basic demographic information, including patient name, gender, birth date, and age.
- **Problems & Conditions:** Displays recorded medical problems and conditions, including clinical status and onset date. Patients can filter records by clinical status and onset year.
- **Care Plans:** Displays available care plans, including category, reason, activity, period, and status. Patients can filter records by care plan status and period year.
- **My Notes:** Provides a free-text area where patients can enter personal health notes. Notes are automatically saved in the browser for later access using the same browser and patient identity.
- **Share Your Health Information:** Generates a SMART Health Link and QR code to share an encrypted patient summary.
- **Health Check:** Provides a separate page for basic app navigation.

The interface was also redesigned using Bootstrap to provide a consistent teal color theme, responsive layout, navigation buttons, organized information cards, and patient-friendly labels.

---

## Requirement 2: FHIR Data Retrieval and Use

### FHIR Resources

The application uses FHIR R4 resources to retrieve and display patient-specific health information.

| FHIR Resource | Purpose | How the App Uses It |
|---|---|---|
| Patient | Identifies the patient and provides demographic information. | Displays patient name, gender, birth date, and calculated age. |
| Condition | Represents medical problems and conditions. | Populates the Problems & Conditions table with clinical status and onset date. |
| CarePlan | Represents plans addressing a patient's healthcare needs. | Populates the Care Plans table with category, reason, activity, period, and status. |

### FHIR Requests and Relationships

The application uses the authenticated SMART on FHIR client to access the FHIR server after the patient authorizes access.

- **Patient:** The application reads the currently authenticated patient's record using the patient context provided through the SMART launch.
- **Condition:** Condition records are retrieved for the authenticated patient and used to populate the Problems & Conditions table.
- **CarePlan:** CarePlan records are retrieved for the authenticated patient and used to populate the Care Plans table.

The resources are connected through their patient references, allowing the application to display information associated with the signed-in patient.

CarePlan reasons are interpreted using the CarePlan `addresses` relationship, which can reference Conditions addressed by the care plan. When a corresponding condition cannot be identified or displayed, the application uses a fallback label rather than exposing an unresolved identifier.

### How Returned Data Is Used

The application processes the returned FHIR resources and extracts relevant fields for display:

- Patient demographic fields are used to populate the Patient Information card.
- Condition clinical status and onset date are used to organize and filter the Problems & Conditions table.
- CarePlan category, reason, activity, period, and status are used to populate and filter the Care Plans table.
- CarePlan periods and Condition onset dates are used to generate year-based filters from the available patient records.

The application also uses the available Patient, Condition, and CarePlan information when generating the shareable patient summary.

---

## Requirement 3: SMART Workflow and Settings

### SMART on FHIR Configuration

My Health Notes uses the SMART on FHIR authorization framework to allow patients to securely authorize access to their health information.

The application is designed for FHIR R4 and uses the SMART on FHIR JavaScript client library, `fhirclient` version 3.0.1.

The application is hosted as static files through GitHub Pages and does not require a custom application backend.

### Authorization Workflow

The sign-in process is divided between two HTML files:

1. **Launch (`launch.html`):** Starts the SMART authorization process using `FHIR.oauth2.authorize()`. The patient is redirected to the configured authorization server to sign in and authorize access.
2. **Authorization:** The SMART authorization server authenticates the patient and obtains the authorization needed to access the permitted FHIR resources.
3. **Redirect:** After authorization, the patient is redirected to the application's configured redirect page.
4. **Dashboard (`index.html`):** Uses `FHIR.oauth2.ready()` to complete the authorization process and obtain the authenticated FHIR client.
5. **FHIR Data Access:** The authenticated client accesses the patient's authorized FHIR resources and displays the returned information.

### Library and Technologies

- **SMART on FHIR:** Provides the authorization framework.
- **fhirclient 3.0.1:** Handles SMART authorization and FHIR client access.
- **FHIR R4:** Defines the healthcare resources used by the application.
- **Bootstrap 5.3.3:** Provides responsive layout and user interface components.
- **GitHub Pages:** Hosts the static application files.

### SMART Configuration Details

The application requires a registered SMART client and a configured redirect URI that matches the deployed application.

The authorization server must support the requested FHIR R4 resources and allow the application's registered redirect URI.

The requested authorization scopes are configured in `launch.html`. They should be reviewed against the actual application configuration when testing or deploying the application.

---

## Requirement 4: Accurate and Understandable Information

### Patient-Friendly Presentation

My Health Notes is designed to make health information easier for patients to understand and navigate.

The application uses:
- Clearly labeled sections and tables.
- Patient-friendly resource labels rather than relying on raw FHIR terminology.
- Filters to help patients locate specific problems, conditions, and care plans.
- Date formatting that makes clinical dates easier to read.
- Consistent styling and navigation to move between sections.

### Handling Missing or Unavailable Data

The application accounts for fields that may be missing, incomplete, or difficult to interpret.

Examples include:

- Missing or unavailable patient information is not assumed or fabricated.
- Condition records are organized using their available onset dates. Records without usable onset dates are placed after records with dates.
- CarePlan reasons that cannot be resolved to a meaningful condition display **"Not recorded"** rather than an unresolved identifier.
- Missing information is not replaced with invented clinical details.

### Data Limitations

The application displays only information returned by the connected FHIR server and authorized by the patient.

The completeness of the information depends on the patient's medical record and the capabilities of the connected FHIR server. A missing record in the application does not necessarily mean that the patient does not have that condition or care plan.

The application organizes and displays available information but does not independently validate clinical accuracy, determine diagnoses, or replace professional medical advice.

---

## Requirement 5: Responsible Development

### Synthetic and Test Data

The application is designed to be tested using synthetic or test patient records from a compatible SMART on FHIR testing environment, such as the SMART Health IT sandbox.

Test records should be used for development and demonstrations rather than real patient information. The application should not be assumed to be approved for production use with protected health information.

### Secret and Credential Protection

The application is hosted as static files on GitHub Pages and does not use a custom backend to store patient records.

The SMART client configuration must use an appropriate public-client authorization flow. A client secret or other private credential must not be embedded in publicly accessible HTML or JavaScript files.

Authorization tokens and patient information should be handled carefully and should not be exposed through source code, screenshots, logs, or public demonstrations.

### My Notes: Local Storage and Privacy

The My Notes feature uses browser `localStorage` to save personal notes associated with the signed-in patient's FHIR ID.

Important limitations include:

- Notes remain available when the same patient signs in again using the same browser profile and device.
- Notes are not sent to the FHIR server.
- Notes are not included in the generated SMART Health Link summary.
- Notes do not automatically synchronize across different devices or browsers.
- Clearing browser site data may permanently erase locally stored notes.
- Browser `localStorage` is not encrypted or password-protected by this application. Anyone with access to the same browser profile may be able to access the notes.

Patients should use a trusted device and sign out when finished. Sensitive information should not be entered into the notes field.

### Implementation Limitations

My Health Notes is a static web application and does not include a custom backend, centralized database, or cross-device note synchronization.

The Share feature uses the configured SMART Health Link demonstration hosting service. Generated links and QR codes should be treated as sensitive because they provide access to shared health information.

The application is intended as a patient information and organization tool. It is not a replacement for a healthcare provider, medical record system, or professional medical advice.

---

## Requirement 6: "Kill the Clipboard" Feature

### Electronic Sharing of Patient Health Information

My Health Notes addresses the goal of "Kill the Clipboard" through its **Share Your Health Information** feature.

Instead of requiring patients to manually copy information or rely on paper summaries, the application provides a way to generate a SMART Health Link and QR code containing an encrypted patient summary.

The generated summary uses available patient information, Conditions, and CarePlans to create a shareable health information document.

This feature supports more convenient electronic sharing of patient information and can help patients communicate relevant health information with others involved in their care.

The generated SMART Health Link and QR code should be shared carefully because they provide access to sensitive health information.

---

## Project Structure

| File | Description |
|---|---|
| `launch.html` | Starts the SMART on FHIR sign-in and authorization process. |
| `index.html` | Main patient dashboard, FHIR data display, My Notes, and health information sharing. |
| `health.html` | Health Check page. |
| `My Health Notes Logo.png` | Application logo. |

## Application Link

[My Health Notes — GitHub Pages](https://jocelynbernal-dev.github.io/FHIR12345/)

**Application slogan:** Your Health, Your Plan, Your Power.
