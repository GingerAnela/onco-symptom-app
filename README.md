# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox and sees their own record: identity first, then recent results (body measures, blood counts, blood pressure and cholesterol) with trend charts for the blood counts. The app only reads data. It never creates or updates resources.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows the patient's identity, recent results, and blood count trends. Static CSS and JavaScript are in the page. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the patient's record.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in and data

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). After sign-in, `index.html` reads the Patient resource with `client.patient.read()`. It then makes one Observation search for the signed-in patient's id, using these LOINC codes:

| Group | Results (LOINC) |
| --- | --- |
| Body measures | Height (8302-2), Weight (29463-7), BMI (39156-5) |
| Blood counts | White blood cells (6690-2), Neutrophils absolute count (751-8), Hemoglobin (718-7), Platelets (777-3) |
| Blood pressure and cholesterol | Blood pressure panel (85354-9) with systolic (8480-6) and diastolic (8462-4), HDL (2085-9), LDL (13457-7) |

The page shows the most recent value for each result, with its unit and date. Missing values show "Not recorded". The blood count trend charts use up to the last 10 dated results for each count.

The sign-in scope is `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read`. The page only uses Patient and Observation. [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

