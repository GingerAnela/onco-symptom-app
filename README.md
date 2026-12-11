# Oncology Symptom Tracker

A patient-facing SMART on FHIR app for GitHub Pages. Patients sign in to the SMART Health IT R4 sandbox, review their record, and record cancer treatment symptoms between visits. Entries feed a longitudinal chart, toxicity-category filters, a de-identified CSV export, and an encrypted SMART Health Link that includes the symptom history.

The app is read-only against FHIR. It does not write to the medical record.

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
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `.gitattributes` | Repository line-ending settings. |
| `README.md` | Setup, use, data-handling, and limitations. |

## Publish the app

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. Open `launch.html` and sign in as a patient. The app returns to `index.html` and shows the record and symptom tracker.
4. To make a health link work for someone else, download `ips.txt` from **Create health link**, commit it at the repository root, and push. See [SMART Health Link](#smart-health-link).

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with file paths directly under that root. See [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Patient sign-in

`launch.html` starts a patient standalone launch against the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). It requests:

```text
launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read
```

`clientId` is `my_web_app` and `redirectUri` is `index.html`. Sign-in logic lives only in `launch.html`; do not move it into `index.html`.

The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser from the resources it can read. The app uses FHIR R4 and performs reads only.

## Using the symptom tracker

1. Sign in and scroll to **Symptom tracker**.
2. Set the date and time. Both default to now, and either can be changed for an entry recorded earlier.
3. Choose a symptom and move the severity slider. The label updates from None through Very severe.
4. Select **Save symptom**. The stats, chart, and entry history update immediately.
5. Use the toxicity-category chips to focus the chart and history. **All categories** restores the full view.
6. Use **Remove** on an entry to delete it from this browser.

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
2. The browser downloads `ips.txt`. Commit that file at the repository root and push it.
3. Copy the link or scan the QR code. A SMART Health Link viewer such as the [TCP dev viewer](https://viewer.tcpdev.org/shlink.html#shlink:/) can open it once the file is live.

Each new link creates a new `ips.txt` at the same path. Commit the newest file; older links stop working when it is replaced. The payload uses sandbox data only. Do not use it with real patient information.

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
- The SMART Health Link payload is encrypted, but the downloaded `ips.txt` is a static public file on GitHub Pages. Treat it as disclosable and use sandbox data only.
- The CSV is de-identified with a random study ID, not a legal anonymization determination.
- The sign-out link reloads the app. It does not erase browser-stored symptom entries.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Sign-in does not start | Open `launch.html` directly and confirm the sandbox is reachable. |
| Sign-in returns an error | Confirm `redirectUri` is `index.html` and the app is served from the same GitHub Pages path. |
| Record sections are empty | The selected sandbox patient may have no matching resources. Try another sandbox patient. |
| Entries disappear | Browser storage may be unavailable or cleared. Check the storage notice above the form. |
| Health link does not open | Commit the newest downloaded `ips.txt` at the repository root and confirm it is deployed. |
| CSV opens with odd characters | Open it as UTF-8. The file includes a byte order mark for Excel. |

## References

- [NCI PRO-CTCAE](https://healthcaredelivery.cancer.gov/pro-ctcae/) — patient-reported symptomatic adverse events and toxicity domains.
- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) — OAuth 2.0 launch and scopes for SMART on FHIR apps.
- [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/) — IPS content and FHIR representation.
- [HL7 SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) — SMART Health Link format.
- [HL7 FHIR R4 Observation](https://hl7.org/fhir/R4/observation.html) — symptom observations in the shared summary.
- [GitHub Pages documentation](https://docs.github.com/en/pages) — publishing from a repository branch.
