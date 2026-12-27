# Oncology Symptom Tracker

A patient-facing SMART on FHIR app for GitHub Pages. Test patients sign in through a simulated patient login and the SMART Health IT R4 sandbox, review their record, and record cancer treatment symptoms between visits. Entries feed a longitudinal chart, toxicity-category filters, a de-identified CSV export, and an encrypted SMART Health Link that includes the symptom history.

The app is read-only against FHIR. It does not write to the medical record.


## Submission requirements

These sections map the app and repository to the five required HL7 recording areas and the optional Kill the Clipboard feature. The live demonstration and code walkthrough are in the recorded presentation; this README is supporting documentation.

### Requirement 1: Working app and clear purpose

The app is a patient-facing oncology symptom tracker built on SMART on FHIR. A patient signs in (simulated in this demo, with authorization by the SMART Health IT R4 sandbox), reviews record data the app is allowed to read, and records symptoms between visits using a date, time, symptom, and PRO-CTCAE severity. The app turns those entries into a longitudinal chart, category filters, summary statistics, a de-identified CSV, and a shareable International Patient Summary.

**Intended user:** patients in cancer treatment, using the app between visits.

The problem is the gap between visits: symptoms that occur at home are often not captured in a structured way. The app gives the patient a place to record them and a deliberate way to share them. It is not a diagnostic tool, an EHR replacement, or an automatic monitoring service.

- Live patient sign-in: [https://gingeranela.github.io/onco-symptom-app/launch.html](https://gingeranela.github.io/onco-symptom-app/launch.html)
- App after sign-in: [https://gingeranela.github.io/onco-symptom-app/](https://gingeranela.github.io/onco-symptom-app/)
- Repository: [https://github.com/GingerAnela/onco-symptom-app](https://github.com/GingerAnela/onco-symptom-app)

**Changes from the starter app.** The starter app already signed a patient in, listed problems, allergies, medications, immunizations, and results, and built an International Patient Summary with a SMART Health Link and QR code. It hosted the encrypted file on a public demo server, and this app still does. Its section searches turned any failed request into an empty list, so a failure looked the same as "None recorded". This version adds:

- A PRO-CTCAE symptom tracker: 19 symptoms in 7 toxicity categories, each entry with a date, time, and 0–4 severity.
- Last-7-day statistics, a 14-day daily average severity chart, and toxicity-category filters for the chart and entry history.
- A de-identified CSV export that uses a random study ID.
- Blood count trend charts and a recent-results table limited to selected LOINC codes.
- Symptom entries included in the shared International Patient Summary, as Observation resources plus a patient-reported symptoms section.
- Separate messages for a failed request ("Could not load this section") and an empty result ("No known allergies" for allergies, "None recorded" elsewhere).
- Plain-language loading and error messages.
- A fever check: home temperatures, with a "call your care team right away" alert at 100.4°F (38°C) or higher ([CDC guidance](https://www.cdc.gov/cancer-preventing-infections/patients/fever.html)). The app does not notify anyone.
- A "Questions for my next visit" box. Questions and temperatures are included in the health link.
- A simulated patient login listing 43 sandbox test patients with a cancer condition.
- An optional patient picker at `launch/launch.html`.

### Requirement 2: FHIR data retrieval and use

The app uses FHIR R4 reads only. After authorization, `index.html` calls `FHIR.oauth2.ready()`, reads the patient context, and calls `client.patient.read()` for the Patient resource. It then queries the FHIR server for the resources the patient authorized: Observations for selected laboratory and vital-sign LOINC codes, Conditions, AllergyIntolerances, MedicationRequests, and Immunizations. The record sections render those resources; the patient identity comes from the Patient resource.

| Resource | Request | Used for |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, gender, birth date, and age |
| Observation | `Observation?patient={id}&code={LOINC codes}&_sort=-date&_count=200` | Recent results and blood count trends |
| Condition | `Condition?patient={id}&_count=50` | Problems list |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=50` | Allergies list |
| MedicationRequest | `MedicationRequest?patient={id}&_count=50` | Medications list |
| Immunization | `Immunization?patient={id}&_count=50` | Immunizations list |

The Observation search asks for these LOINC codes: height 8302-2, blood pressure panel 85354-9 (systolic 8480-6, diastolic 8462-4), HDL 2085-9, LDL 13457-7, weight 29463-7, BMI 39156-5, white blood cells 6690-2, neutrophils 751-8, hemoglobin 718-7, and platelets 777-3. Every request is scoped to the signed-in patient's ID from the launch context. Blood pressure is read from the panel's components, and the other results are matched by code.

The app does not create, update, or delete FHIR resources. Symptom entries are stored in browser `localStorage`, not written to the FHIR server. The shared International Patient Summary is assembled in the browser because the sandbox does not expose `Patient/$summary`.

### Requirement 3: SMART workflow and settings

This is a patient standalone launch, not an EHR launch. `launch.html` constructs the sandbox `iss`, then calls `FHIR.oauth2.authorize()` with these settings:

| Setting | Value in this app |
| --- | --- |
| Launch type | Patient standalone (`launchOptions[0] = 3`) |
| FHIR server base URL (`iss`) | A sandbox URL built from `https://launch.smarthealthit.org/v/r4/sim/` plus the encoded launch options |
| Client ID | `my_web_app` |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` |
| Redirect URI | `index.html`, resolved by the SMART client to `https://gingeranela.github.io/onco-symptom-app/index.html`. The optional patient picker at `launch/launch.html` uses `../index.html`, which resolves to the same URL. |
| Authorization call | `FHIR.oauth2.authorize()` in `launch.html` (and in `launch/launch.html` for the picker) |
| Return and initialization | `FHIR.oauth2.ready()` in `index.html` |

In production, the app is registered with the organization that operates the authorization server for the FHIR endpoint named by `iss`. Registration binds the client ID to the exact redirect URI. This demo uses the sandbox public client `my_web_app`, so no client secret is stored in the repository.

The app completes the SMART authorization-code flow. The browser is sent to the authorization server named by `iss`; after the user authorizes the request, the app returns to `index.html` with an authorization code and state. `FHIR.oauth2.ready()` completes the token exchange and supplies the authorized client and patient context. The app does not read from an open FHIR server or skip SMART authorization. When the patient is chosen on the app's simulated login, the sandbox's own sign-in screen is skipped, but the Approve screen and authorization code exchange still happen.

#### Launch type, `iss`, and discovery

The app starts a patient standalone launch: the user opens `launch.html` directly rather than being launched from inside an EHR. Because no EHR supplies a server address or patient, `launch.html` builds the `iss` itself. The sandbox reads the encoded launch options in the `iss` path; the first option, `3`, selects a patient standalone launch. In this demo the patient is chosen on the simulated login in `launch.html`, which tells the sandbox to skip its own sign-in screen, and the `launch/patient` scope asks the server to return that patient as launch context.

The `fhir-client` library (version 3.0.1, loaded from jsDelivr) uses the `iss` to find the server's authorization and token endpoints. SMART servers publish these in a discovery document at `.well-known/smart-configuration` under the FHIR base URL, so the app does not hard-code them.

#### Client ID

The client ID `my_web_app` tells the authorization server which application is asking. It is public and identifies the app only. It is not a client secret, which proves identity and must stay private, and it is not an access token, which is issued after sign-in and grants access to data. This is a public browser app, so there is no secret to keep.

#### Scopes

| Scope | Meaning | Why the app needs it |
| --- | --- | --- |
| `launch/patient` | Ask the server to establish a patient as launch context | Standalone launch has no EHR to supply a patient |
| `openid` and `fhirUser` | Sign-in identity and a reference to the signed-in user | Identify the person who signed in |
| `patient/Patient.read` | Read the Patient resource for the context patient | Name, gender, birth date, and age |
| `patient/Observation.read` | Read the patient's Observations | Laboratory and vital-sign results and blood count trends |
| `patient/Condition.read` | Read the patient's Conditions | Problems list |
| `patient/AllergyIntolerance.read` | Read the patient's allergy records | Allergies list |
| `patient/MedicationRequest.read` | Read the patient's medication requests | Medications list |
| `patient/Immunization.read` | Read the patient's immunizations | Immunizations list |

All data scopes are read-only and limited to the one patient in context. The scopes granted can differ from the scopes requested: a server or the user can grant fewer, and the access token response lists what was actually granted. A resource whose scope was not granted cannot be read, so its section would show "Could not load this section" rather than "No known allergies" or "None recorded".

#### End-to-end flow

1. The patient opens `launch.html`. It builds the `iss` and calls `FHIR.oauth2.authorize()`.
2. The library finds the authorization endpoint from the server's discovery document and redirects the browser there, sending the client ID, scopes, redirect URI, and a state value.
3. The patient signs in at the sandbox, chooses a patient, and approves the scopes.
4. The server redirects the browser to `index.html` with an authorization code and the state.
5. `FHIR.oauth2.ready()` runs on `index.html`. It checks the state, exchanges the code at the token endpoint for an access token, and stores the session in the browser.
6. The token response includes the patient ID. `ready()` returns a client that already holds the token and patient context.
7. `client.patient.read()` and the resource queries send the access token with each FHIR request, limited to the context patient.

The redirect URI must match the registered value exactly. Otherwise the authorization server refuses to send the code back.

### Requirement 4: Accurate and understandable information

Patient-facing sections use plain labels and show the source data without inventing clinical meaning. The app distinguishes a failed request from an empty result: a failed section says "Could not load this section", while a successful query with no resources says "No known allergies" in the allergy list and "None recorded" elsewhere. A failed allergy request is never presented as "No known allergies". This wording is a choice for the sandbox demonstration: an empty result does not confirm that a clinician asked about allergies, so real use would need that confirmed in the record. A single result with no value shows "Not recorded", so it is not mistaken for a normal value. The record view shows patient identity, results, problems, allergies, medications, and immunizations; the symptom view shows severity labels from None through Very severe and a PRO-CTCAE category for each symptom.

The app states its limits in the interface and documentation. Results are limited to the LOINC codes the app requests, not the whole chart. Symptoms are patient-reported and stored locally. Sharing is manual. The app does not provide real-time provider monitoring, diagnosis, or treatment advice.

### Requirement 5: Responsible development

Development used synthetic sandbox data only. The app is read-only against FHIR, requests the minimum read scopes needed for the features it demonstrates, and does not write to the medical record. Access tokens and token responses are not displayed in the interface or documentation. The recording avoids showing tokens or secrets. The login screen is a simulation: its shared demo password (11111) is visible in the page source and is not security. A real deployment must remove the patient list and password box and use the health system's authorization server.

Symptom data stays in the browser unless the patient exports a CSV or creates a health link. The CSV uses a random study ID and omits direct identifiers, but it is not automatically anonymous; small samples and exact dates can still permit re-identification. A health link uploads an encrypted copy of the summary, including symptom entries, to the public SHL demo server at `api.vaxx.link`, a third-party service. The decryption key is only in the link, but the demonstration uses sandbox data only. Research use requires IRB or privacy review, consent, retention rules, and a production architecture with authentication and audit logging.

### Requirement 6: Kill the Clipboard

The app includes a patient-controlled sharing feature that reduces repeated data entry. **Create health link** assembles an International Patient Summary that includes the patient record, problems, allergies, medications, immunizations, selected results, and the patient's symptom Observations and narrative symptom section. It encrypts the bundle, hosts the encrypted file on the public SHL demo server, creates a SMART Health Link and QR code, and lets the patient give the link or QR code to a clinician instead of repeating the same history on paper.

What works today: the app encrypts the summary in the browser, uploads it to the demo server, and generates the link and QR code. A SMART Health Link viewer can open the summary right away, with no file to publish. What is planned: selective sharing by symptom, result, vital sign, or whole chart, with a separate bundle and key for each link; expiration, revocation, and passcode options; and hosting under the project's own control instead of a public demo server. The current static app does not push data to a provider or EHR automatically.

## What patients can do

- See their name, gender, birth date, and age after sign-in.
- Review recent results, blood count trends, problems, allergies, medications, and immunizations from the sandbox record.
- Record a symptom with a date, time, symptom name, and PRO-CTCAE severity from 0 (none) to 4 (very severe).
- Track 19 symptoms across 7 PRO-CTCAE toxicity categories: gastrointestinal, constitutional, skin, neurologic, pain, respiratory, and psychological.
- See last-7-day counts, average severity, most reported symptom, highest severity, and a same-day summary.
- View a 14-day daily average severity chart and filter both the chart and entry history by toxicity category.
- Review, scroll, and remove past entries. History is newest first and caps at 100 rows.
- Download a CSV of symptom entries for research or care.
- Create a SMART Health Link with QR code that contains the International Patient Summary plus the symptom history.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home, OAuth redirect target, patient record, symptom tracker, and SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `launch/launch.html` | Optional patient picker. Opens the SMART patient browser so you can choose any sandbox patient, then calls `FHIR.oauth2.authorize()` with redirect `../index.html`. |
| `prompts/observations-and-ui.md` | Student prompt for adding observation reads and a cleaner record page. Documentation only; the app does not load it. |
| `File-Purpose.csv` | Spreadsheet listing files and their purposes. Documentation only; the app does not load it. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `.gitattributes` | Repository line-ending settings. |
| `README.md` | Setup, use, data-handling, and limitations. |

## Run the deployed app

1. Open the [patient sign-in page](https://gingeranela.github.io/onco-symptom-app/launch.html).
2. On **Patient Login**, choose a name under **Username**, enter the demo password `11111`, and select **Login**.
3. `launch.html` starts a **patient standalone** launch against the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). On the sandbox page, select **Approve** for the read-only scopes. No client secret or API key is required for this public client.
4. The browser returns to `index.html`. The app exchanges the authorization code for a token, reads the patient context, and shows the record and symptom tracker.
5. A successful launch ends on **My oncology summary**, which shows the patient's name, gender, birth date, and age, followed by the Symptom tracker, Recent results, and the summary sections.
6. To test a health link, select **Create health link** and open the link or scan the QR code in a SMART Health Link viewer. See [SMART Health Link](#smart-health-link).

**Settings to enter:** none. The client ID (`my_web_app`), scopes, and redirect URI are fixed in `launch.html` and listed under Requirement 3. On the login page, choose any listed test patient, then approve the scopes.

Use sandbox data only. Do not enter real patient information.

| Page | Live URL |
| --- | --- |
| App, after sign-in | [https://gingeranela.github.io/onco-symptom-app/](https://gingeranela.github.io/onco-symptom-app/) |
| Health check | [https://gingeranela.github.io/onco-symptom-app/health.html](https://gingeranela.github.io/onco-symptom-app/health.html) |
| Patient sign-in | [https://gingeranela.github.io/onco-symptom-app/launch.html](https://gingeranela.github.io/onco-symptom-app/launch.html) |
| Patient picker (optional) | [https://gingeranela.github.io/onco-symptom-app/launch/launch.html](https://gingeranela.github.io/onco-symptom-app/launch/launch.html) |

## Publish the app

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. Open `launch.html` and sign in as a patient. The app returns to `index.html` and shows the record and symptom tracker.
4. Select **Create health link**. The encrypted summary is hosted on the public SHL demo server, so no extra file needs to be committed. See [SMART Health Link](#smart-health-link).

For a fork, replace the owner and repository in the URLs. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with file paths directly under that root. See [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Patient sign-in

`launch.html` starts a patient standalone launch against the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). It requests:

```text
launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read
```

`clientId` is `my_web_app` and `redirectUri` is `index.html`. Sign-in logic lives only in `launch.html` and `launch/launch.html`; do not move it into `index.html`.

The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser from the resources it can read. The app uses FHIR R4 and performs reads only.

## Using the symptom tracker

1. Sign in and scroll to **Symptom tracker**.
2. Set the date and time. Both default to now, and either can be changed for an entry recorded earlier.
3. Choose a symptom and move the severity slider. The label updates from None through Very severe.
4. Select **Save symptom**. The stats, chart, and entry history update immediately.
5. Use the toxicity-category chips to focus the chart and history. **All categories** restores the full view.
6. Use **Remove** on an entry to delete it from this browser.
7. Under **Fever check**, enter a temperature in °F. At 100.4 or higher the alert stays up for 24 hours unless the reading is removed.
8. Type under **Questions for my next visit**. Temperatures and questions stay in this browser and are not part of the CSV export.

The severity scale and toxicity categories follow the [NCI PRO-CTCAE](https://healthcaredelivery.cancer.gov/pro-ctcae/) framework. The tracker supports care conversations. It does not replace advice from a care team.

### Where symptom data lives

Entries are stored in this browser's `localStorage`, keyed to the signed-in patient ID. They are not sent to a server, uploaded to FHIR, or shared with a provider automatically.

- Data stays on one device and in one browser profile.
- Clearing site data, using private browsing, or switching devices removes access to the entries.
- Anyone with access to the unlocked device and browser profile can read the entries.
- If browser storage is unavailable, the app keeps entries in memory for the current page only and shows a notice.

## Research export

**Download symptom data (CSV)** creates one row per symptom entry with these columns:

```text
study_id,entry_id,symptom_id,symptom,category,severity,severity_label,occurred_at,recorded_at,scale,source
```

- `study_id` is a random identifier generated once per patient and browser. It replaces name, birth date, and medical record number.
- `entry_id` is a random identifier for the entry.
- `occurred_at` is the date and time the patient reports for the symptom. `recorded_at` is when the entry was saved.
- `scale` is `PRO-CTCAE 0-4` and `source` is `patient-reported`.
- Rows are chronological and the file includes a UTF-8 byte order mark for spreadsheet compatibility.

The export is de-identified by design, but it is not automatically anonymous. Exact dates and rare symptoms can identify someone in a small sample. Review the protocol with an institutional review board or privacy officer before collecting or sharing patient data, and obtain appropriate consent.

## SMART Health Link

**Create health link** builds an encrypted International Patient Summary that includes the patient record and the symptom entries as Observation resources plus a patient-reported symptoms text section. It then creates a SMART Health Link and QR code.

1. Select **Create health link**.
2. The browser encrypts the summary and uploads the encrypted file to the public SHL demo server at `api.vaxx.link`.
3. Copy the full link or scan the QR code. Open it in a SMART Health Link viewer such as the [TCP dev viewer](https://viewer.tcpdev.org/). Select **Paste Link** and paste the entire link, including the long string after `#shlink:/`, or select **Use Your Camera** to scan the QR code. Do not open the viewer's bare address on its own, because that opens an empty link. Nothing needs to be committed to the repository.

Each new link creates a new encrypted file and a new key. The decryption key is part of the link, so anyone who has the link can open the summary. The payload uses sandbox data only. Do not use it with real patient information.

## Future work

- A language setting, starting with Spanish, with translations checked by a qualified reviewer, especially safety messages. Record text from the FHIR server may still be in English.
- A larger-text setting.

## Real-time monitoring limits

This is a static GitHub Pages app with no backend. It cannot push symptom entries to a provider, an EHR, or a monitoring dashboard in real time. A provider sees symptom data only when the patient shares a SMART Health Link or CSV file. Refreshing the patient's page does not notify anyone.

Real-time provider monitoring needs an architecture this repository does not include:

- A secure backend with user authentication and audit logging, or a HIPAA-eligible managed database.
- Patient authorization to write data to FHIR, such as `patient/QuestionnaireResponse.write` or `patient/Observation.write`, or a research data store outside the EHR.
- A provider-facing view with role-based access, alerting, and a defined clinical workflow for responding.
- Privacy review, consent, retention rules, and breach procedures before any real patient data is collected.

Until that exists, describe this app as a patient-facing tracker with manual sharing, not as a remote monitoring system.

## Privacy and security notes

- The app reads from the SMART sandbox and does not write to FHIR.
- Symptom entries stay in browser storage until the patient downloads a CSV or creates a health link.
- The SMART Health Link payload is encrypted in the browser before it is uploaded to a public demo server. The key is only in the link. Treat the link as disclosable and use sandbox data only.
- The CSV is de-identified with a random study ID, not a legal anonymization determination.
- The sign-out link reloads the app. It does not erase browser-stored symptom entries.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Sign-in does not start | Open `launch.html` directly and confirm the sandbox is reachable. |
| Sign-in returns an error | Confirm `redirectUri` is `index.html` and the app is served from the same GitHub Pages path. |
| Record sections are empty | The selected sandbox patient may have no matching resources. Try another sandbox patient. |
| Entries disappear | Browser storage may be unavailable or cleared. Check the storage notice above the form. |
| Health link does not open | Make sure the link was created after signing in and finished loading. If the page shows "Could not create a health link", the public demo server may be unavailable; try again later. |
| Viewer shows "Unexpected end of JSON input" | The link is incomplete or is the viewer's bare address. Use the full link from **Create health link**, or scan the QR code. |
| CSV opens with odd characters | Open it as UTF-8. The file includes a byte order mark for Excel. |

## References

- [NCI PRO-CTCAE](https://healthcaredelivery.cancer.gov/pro-ctcae/) — patient-reported symptomatic adverse events and toxicity domains.
- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) — OAuth 2.0 launch and scopes for SMART apps.
- [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/) — IPS content and FHIR representation.
- [HL7 SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) — SMART Health Link format.
- [HL7 FHIR R4 Observation](https://hl7.org/fhir/R4/observation.html) — symptom observations in the shared summary.
- [GitHub Pages documentation](https://docs.github.com/en/pages) — publishing from a repository branch.
