# GLP-1 Medical Intake Form Checklist (US DTC Telehealth)

> *Disclaimer: Engineering and operational reference grounded in FDA prescribing information for Wegovy (semaglutide) and Zepbound (tirzepatide). Not medical or legal advice—licensed clinicians must review and customize questions per state board rules and clinical protocols.*

## 1. Identity, State & BMI Eligibility
- [ ] **Patient Physical State:** Confirm the patient's physical state at the time of evaluation to route to a clinician licensed in that state (see [us-state-telehealth-rules.json](../data/us-state-telehealth-rules.json)).
- [ ] **Government ID Verification:** Photo ID upload (and optional selfie match) to verify identity and prevent duplicate or fraudulent orders.
- [ ] **Height, Weight & Auto-Calculated BMI:**
  - `BMI >= 30 kg/m²`, **OR**
  - `BMI >= 27 kg/m²` with **at least one weight-related comorbidity** (e.g., hypertension, dyslipidemia, type 2 diabetes, obstructive sleep apnea, or cardiovascular disease).

## 2. Prior GLP-1 / Weight-Loss Medication History
- [ ] **Prior or Current Use:** Semaglutide, tirzepatide, or other GLP-1/GIP receptor agonists.
- [ ] **Dose & Tolerability:** Current dose, date of last injection, and any GI or systemic side effects.
- [ ] **Dose-Continuity Proof (Conditional):** Optional photo of current prescription label if requesting a non-starting titration dose.

## 3. Absolute Contraindications & Pregnancy (Hard Disqualifiers)
- [ ] **Medullary Thyroid Carcinoma (MTC):** Personal or family history of MTC (*FDA Boxed Warning*).
- [ ] **MEN 2:** Personal history of Multiple Endocrine Neoplasia syndrome type 2.
- [ ] **Serious Hypersensitivity:** Known anaphylaxis or angioedema to semaglutide, tirzepatide, or product excipients.
- [ ] **Pregnancy / Family Planning:** Currently pregnant, breastfeeding, or trying to conceive (Wegovy label advises discontinuing at least 2 months before a planned pregnancy).

## 4. Clinical Warnings & Medical History (Clinician Escalation Flags)
- [ ] **Pancreatitis & Gallbladder:** History of acute pancreatitis or gallbladder disease (cholelithiasis, cholecystitis).
- [ ] **Severe GI Disease:** Severe gastroparesis or chronic gastrointestinal motility disorders.
- [ ] **Diabetic Retinopathy:** Type 2 diabetes with a history of diabetic retinopathy.
- [ ] **Renal Impairment:** Baseline kidney disease or history of acute kidney injury.
- [ ] **Mental Health:** History of depression, suicidal ideation, or unusual mood changes.
- [ ] **Upcoming Procedures:** Planned surgery or procedure requiring general anesthesia or deep sedation (aspiration risk from delayed gastric emptying).

## 5. Current Medications & Allergies
- [ ] **Medication List:** All prescription drugs, OTC medications, and supplements.
- [ ] **Insulin / Sulfonylureas:** Flag concomitant use due to hypoglycemia risk (clinician may need to reduce dose).
- [ ] **Oral Hormonal Contraceptives (Tirzepatide):** Flag patients on oral contraceptives; advise switching to a non-oral method or adding a barrier method for 4 weeks after initiation and each dose escalation.
- [ ] **Allergies:** Drug and excipient allergies with specific reaction details.

## 6. Telehealth Informed Consent & 503A Disclosures
- [ ] **Telehealth Consent:** Privacy/technology risks, asynchronous vs. synchronous modality, and right to in-person care.
- [ ] **GLP-1 Risk/Benefit Consent:** Acknowledgement of FDA boxed warning and common GI side effects.
- [ ] **Compounded 503A Disclosure (if applicable):** Explicit notice that compounded medications are **not FDA-approved**, paired with clinician documentation of the **patient-specific clinical rationale** (e.g., excipient allergy or custom titration).

---

## Implementation Note: Adaptive Intakes & PHI Hygiene

Static 50-question forms kill DTC conversion. Use **adaptive conditional branching**—for example, show dose-continuity upload only when `prior_glp1 = true`, and trigger an immediate disqualifier screen if `MTC`, `MEN 2`, or `pregnancy = true`. Never fire Meta, TikTok, or Google Ads pixels inside PHI intake steps.

If you do not want to build conditional intake logic, BAA storage, and clinician webhooks from scratch, [Turbopills](https://www.turbopills.com) ships adaptive HIPAA-compliant GLP-1 intakes, BMI/TDEE calculators, and 50-state clinician routing out of the box.
