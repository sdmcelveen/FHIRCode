# FHIRCode | SMART Patient App

[Open the app](https://sdmcelveen.github.io/FHIRCode/) · [Start patient sign-in](https://sdmcelveen.github.io/FHIRCode/launch.html) · [Check hosting](https://sdmcelveen.github.io/FHIRCode/health.html)

FHIRCode lets a patient review recent results, medication requests, allergies, immunizations and insurance coverage before a visit. It runs in the browser and uses a standalone [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) to read one patient's record from the [SMART Health IT FHIR R4 sandbox](https://launch.smarthealthit.org/).

**Use synthetic sandbox data only.** This demonstration is intended for evaluation and education.

## Reviewer walkthrough

1. Open the app and select **Sign in**. Follow the sandbox prompts to select a test patient and authorize access.
2. On **My patient record**, check the name and birth date under **Patient identity**. Compare them with the patient you selected.
3. Review **Recent results** and the history sections. Data varies by patient. If you see “This sandbox patient has no matching observations,” try another patient after signing out.
4. Under **Share at check-in**, select **Copy link** or scan the QR code. Open the link in a private window to verify that it starts a new sign-in. It contains only the portal launch URL. It grants no access to the current record.
5. Optionally, under **Find nearby care**, choose a care type and enter a sample ZIP code. **Find care** opens Google Maps in a new tab and sends the care type and location to Google. Keep patient details out of this field.
6. Select **Sign out** to clear browser session storage and return to the welcome page.

## SMART launch configuration

| Setting | Value |
| --- | --- |
| Launch mode | Standalone patient launch in a browser |
| Launch URL | `https://sdmcelveen.github.io/FHIRCode/launch.html` |
| OAuth redirect URI | `https://sdmcelveen.github.io/FHIRCode/index.html` |
| Sandbox client ID | `my_web_app` |
| Patient context and identity scopes | `launch/patient` `openid` `fhirUser` |
| FHIR issuer | SMART Health IT R4 simulation URL generated in [launch.html](launch.html) |

The root [launch.html](launch.html) calls `FHIR.oauth2.authorize()`. The sandbox supplies the patient context. On return, [index.html](index.html) calls `FHIR.oauth2.ready()`, reads the selected patient with `client.patient.read()` and searches for related resources by patient ID. The app requests read-only FHIR access.

| Requested scope | What the patient sees |
| --- | --- |
| `patient/Patient.read` | Name, gender, birth date and calculated age |
| `patient/Observation.read` | Height, blood pressure, HDL and LDL cholesterol when available |
| `patient/AllergyIntolerance.read` | Allergies and sensitivities |
| `patient/Immunization.read` | Immunization history |
| `patient/MedicationRequest.read` | Medication requests |
| `patient/Coverage.read` | Insurance coverage |

Searches request 100 resources per page and follow up to 20 pages per resource type. The dashboard shows selected data and may omit parts of a large record. An empty section alone cannot establish that a patient has no relevant history.

## Deployment and troubleshooting

The app uses static HTML and JavaScript with no build step. It loads FHIR Client JS 3.0.1 and QRCode.js 1.0.0 from jsDelivr.

- **GitHub Pages** — In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. Keep `.nojekyll` in the repository root.
- **Hosting check** — Open [health.html](https://sdmcelveen.github.io/FHIRCode/health.html) and look for **OK**. This checks static hosting only. Use the walkthrough to check authorization and FHIR retrieval.
- **Sign-in problems** — Restart from the app's **Sign in** link. Use the root `launch.html` for this submission. The separate `launch/launch.html` patient picker requests different scopes and omits coverage. Never share an OAuth callback URL or access token.
