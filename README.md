# Awesome DTC Telehealth Launch 🚀

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Updated](https://img.shields.io/badge/Updated-December%202026-blue.svg)](#)

**The open-source engineering blueprint, regulatory playbook, and curated stack guide for launching a Direct-to-Consumer (DTC) telehealth brand in the United States** (Weight Loss / GLP-1, Peptides, TRT, Longevity, Men's & Women's Health).

> **Who is this for?** Founders, product engineers, healthcare operators, and AI coding agents building compliant cash-pay telehealth storefronts without spending 12 months stitching together fragmented EHRs, clinician networks, and pharmacy APIs. *(Maintained by [Turbopills](https://www.turbopills.com); cost and timeline ranges without vendor rate cards are editorial estimates.)*

---

## Table of Contents

- [1. The End-to-End DTC Telehealth Architecture](#1-the-end-to-end-dtc-telehealth-architecture)
- [2. Legal & Compliance Blueprint (US)](#2-legal--compliance-blueprint-us)
- [3. Clinician Networks Comparison (2026)](#3-clinician-networks-comparison-2026)
- [4. Turnkey White-Label Platforms vs. Custom Build](#4-turnkey-white-label-platforms-vs-custom-build)
- [5. Reference Implementation (Headless SDK)](#5-reference-implementation-headless-sdk)
- [6. Launch Checklist (Zero to First Script)](#6-launch-checklist-zero-to-first-script)
- [7. FAQ & Common Launch Traps](#7-faq--common-launch-traps)
- [8. Contributing](#8-contributing)

---

## 1. The End-to-End DTC Telehealth Architecture

Unlike standard e-commerce, a US telehealth brand operates across two legally separated layers: **the Commercial Layer (Your Brand / MSO)** and **the Clinical Care Layer (Licensed PC / Clinicians)**.

### Live Order Trace: From Click to Cold-Chain Delivery

To see how data, money, and clinical decisions move without violating Corporate Practice of Medicine (CPOM) rules, follow a real-world example of a GLP-1 patient (**Jordan D., 34, California**) ordering through a DTC brand (**Acme Health**):

```mermaid
sequenceDiagram
    autonumber
    actor Patient as Patient (California)
    participant Brand as Brand Storefront (MSO)
    participant Vault as HIPAA Intake & Billing
    participant MD as 50-State Clinician (CA Licensed)
    participant Rx as 503A Pharmacy API

    Patient->>Brand: Uses BMI calculator & selects Semaglutide ($249/mo)
    Brand->>Vault: Completes adaptive intake (BMI 31.2, no contraindications)
    Vault-->>Patient: Card pre-authorized ($249.00 held, NOT captured)
    Vault->>MD: Routes PHI chart via encrypted BAA webhook
    Note over MD: Async review (~84 min SLA)<br/>Verifies CA state license & clinical fit
    MD->>Rx: Approves & e-prescribes Semaglutide 0.25 mg (3 refills)
    MD-->>Vault: Webhook: status = APPROVED
    Vault-->>Vault: Captures $249.00 & starts 28-day subscription
    Rx-->>Patient: Ships cold-chain package + pushes tracking
```

### Step-by-Step Breakdown (Real Timestamps)

| Step | Timestamp | Layer | What Happens Under the Hood | Compliance Guardrail |
| :--- | :--- | :--- | :--- | :--- |
| **01. Storefront** | `Day 1 · 09:41 AM` | **Commercial (MSO)** | Jordan lands on `acmehealth.com`, checks BMI (`31.2`), and picks a monthly weight-loss plan (`$249/mo`). | No disease-cure claims; clear compounding disclosures. |
| **02. Adaptive Intake** | `Day 1 · 09:48 AM` | **HIPAA Vault** | Answers 12 conditional clinical questions ([GLP-1 intake checklist](templates/glp1-intake-checklist.md)) and uploads government ID. | Zero third-party ad pixels (Meta/TikTok) fired inside PHI steps. |
| **03. Payment Pre-Auth** | `Day 1 · 09:51 AM` | **Commercial (MSO)** | Stripe places a `$249.00` authorization hold on Jordan's card (`**** 4242`). | Funds are **never captured** before a physician approves the Rx. |
| **04. Clinician Review** | `Day 1 · 11:15 AM` | **Clinical (PC)** | Case routes automatically to a **CA-licensed MD/NP**. Doctor reviews chart async and issues e-prescription. | Flat fee paid per evaluation—clinician pay is decoupled from approval rate. |
| **05. Billing Capture** | `Day 1 · 11:16 AM` | **Commercial (MSO)** | `prescription.approved` webhook triggers card capture and activates the 4-week recurring billing cycle. | Automatic void/release if clinician denies eligibility. |
| **06. Pharmacy & Refill** | `Day 2 · 09:02 AM` | **Fulfillment (503A)** | Script routes via API to partner 503A pharmacy, ships cold-chain (`Arrives Fri`), and schedules Week 4 titration check-in. | Patient-specific formulation routed directly to licensed pharmacy. |

---

## 2. Legal & Compliance Blueprint (US)

*Disclaimer: Engineering and operational overview based on US healthcare regulations—not formal legal advice.*

### Corporate Practice of Medicine (CPOM) & MSO/PC Structure
In most US states (including CA, NY, TX, IL), a standard LLC/C-Corp owned by non-physicians **cannot employ doctors or own a medical practice**.
* **Standard Industry Structure:** Your company acts as a **Management Services Organization (MSO)** or Technology Vendor providing software, marketing, and non-clinical operations. A separate **Friendly Professional Corporation (PC)** owned 100% by a licensed US physician employs the clinicians.
* **2025–2026 Regulatory Trend:** States like Oregon (SB 951) and California (SB 351, effective Jan 1, 2026, Cal. Health & Safety Code § 1190 et seq.) bar private-equity and hedge-fund-backed MSOs from interfering with clinical judgment, medical records, billing/coding, clinical hiring/supervision, or patient-volume quotas, and void non-compete and non-disparagement ("gag") clauses (including commenting on PE/hedge-fund revenue-increasing strategies).

### Anti-Kickback, Fee-Splitting & Patient Brokering
Cash-pay telehealth (no insurance/Medicare) is **not exempt** from state anti-kickback laws:
* **Florida Patient Brokering Act (Fla. Stat. § 817.505):** Criminalizes paying or receiving commissions, RevShare, or per-prescription fees for patient referrals—even in 100% cash-pay models.
* **New York Education Law § 6530(19) & 8 NYCRR § 29.1(b)(4):** Prohibit physicians/PAs (§ 6530(19)) and Title VIII licensed professions (8 NYCRR § 29.1(b)(4)) from splitting fees or paying percentage-of-revenue fees for space, equipment, personnel, or administrative services.
* **Compliant Billing Rule:** Clinicians must be compensated per **completed medical evaluation** (flat fee regardless of whether a prescription is approved or denied), and software/MSO fees must reflect Fair Market Value (FMV) rather than a percentage of prescription volume.

### GLP-1 & Peptide Compounding Rules (Late 2026 Update)
* **GLP-1s (Semaglutide / Tirzepatide):** Following the FDA's removal of tirzepatide and semaglutide from the drug shortage list and the district and Fifth Circuit rulings in *Outsourcing Facilities Association v. FDA* (2025–2026), bulk compounding of "essentially a copy" of commercially available GLP-1s is prohibited. Partner 503A pharmacies operate strictly under **patient-specific clinical customization** where the prescriber documents a **significant difference** for an identified individual patient.
* **Peptides (BPC-157, TB-500, Epitalon, Semax, KPV, MOTS-c):** Under the October 30, 2026 HHS **enforcement discretion** policy (`91 FR 68526`), licensed 503A pharmacies can compound these six previously Category 2 peptides (e.g., BPC-157 was removed from Category 2 in April 2026 after nomination withdrawal) under strict bulk-substance, CoA, and reporting conditions while formal 503A bulks-list rulemaking is pending—this does not add them to the 503A bulks list, and storefronts must avoid unapproved disease-treatment claims (FTC/FDA enforcement priority). **NAD+** (503A Category 1) and **Sermorelin** (previously FDA-approved *Geref*) follow separate 503A pathways outside the October 2026 policy.

### HIPAA & Marketing Pixels
* Any platform capturing Protected Health Information (PHI) must sign **Business Associate Agreements (BAAs)** with all downstream vendors and host databases on HIPAA-eligible infrastructure (e.g., AWS with signed BAA).
* **Never fire raw Meta Pixel, TikTok Pixel, or Google Ads tags inside medical intake forms.** Leaks of condition-specific intake answers to ad networks are a primary target for FTC fines and class-action lawsuits.

---

## 3. Clinician Networks Comparison (2026)

If you do not want to build your own 50-state MSO/PC from day one, you can plug into an existing clinician network via API:

| Provider | Model | Coverage & Clinicians | Bring Your Own Pharmacy? | Typical Pricing & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Beluga Health** | Clinician API + optional hosted storefront | 50 states + DC (MD, DO, NP) | **Yes** (*no forced pharmacy / merchant lock-in*) | Dedicated *Technology Operator* track for multi-brand platforms; flat monthly platform fee + volume-tiered per-visit fee quoted via scoping call (0% revshare). |
| **MD Integrations (MDI)** | API-first + white-label widgets | 50 states + DC + Guam (**MD/DO only**; ~52 min avg SLA) | **Yes** (API / webhooks) | Strong for complex custom logic and fast async turnaround; custom volume pricing. |
| **SteadyMD** | Enterprise Clinician Network API | 50 states (MD, DO, NP, PA network; part of DocGo) | **Yes** (partner/preferred pharmacies via API/Surescripts) | Built for high-volume enterprise brands (custom enterprise pricing with minimums/commitments). |
| **OpenLoop** | Full white-label platform + clinician network | 50 states (MD, DO, NP, PA) | Pre-integrated partner pharmacy network (BYO custom) | Full operational wrapper; bundles Launchpad, proprietary EHR, and 503A/503B partner pharmacy network. |
| **DIY NP + Collaborating Docs** | Direct 1099 NPs + supervisor matching | Focus on top 5–6 states first (TX, FL, CA, NY, IL; note CA AB 890 103/104 NP & FL autonomous primary-care NP exceptions) | **Yes** (100% control) | Highest margin (direct 1099 NP consults; Zivian from $500/mo with $0 matching fee, GuardianMD from $850/mo, Collaborating Docs quote-based + $500 one-time matching fee), but requires your own MSO/PC legal setup. |

> For the full 9-provider machine-readable comparison (including MyOrbitHealth, DrCare247, Collaborating Docs, GuardianMD, and Zivian Health), see [data/provider-networks.json](data/provider-networks.json).

---

## 4. Turnkey White-Label Platforms vs. Custom Build

Founders generally choose between three paths to launch:

| Approach | Time to Launch | Upfront Cost | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **Modern Turnkey Infrastructure** *(e.g., [Turbopills](https://www.turbopills.com), Bask Health, OpenLoop)* | **1 – 4 weeks** | Custom / Quote-based | Pre-wired storefront, adaptive intake, clinician network, pharmacy APIs, and subscription billing out of the box. | Less low-level control unless a Headless SDK/API is exposed. |
| **EHR / Practice Management SaaS + Clinician API** *(e.g., Healthie / IntakeQ + Beluga/MDI)* | 4 – 8 weeks | $3,000 – $10,000 *(custom build)* | Modular; strong clinical charting tools (Healthie also offers an API-first cloud EHR). | Requires custom frontend development and separate clinician/pharmacy integrations for high-converting DTC funnels. |
| **Custom Build from Scratch** *(Next.js + Stripe + AWS HIPAA + MDI)* | 4 – 9 months | $50,000 – $150,000+ | Complete IP ownership and bespoke patient journeys. | Slowest time-to-market; heavy compliance, BAA, and webhook maintenance burden. |

> **Why [Turbopills](https://www.turbopills.com) stands out for modern DTC brands:** Unlike legacy EHR wrappers or platforms with $10k+ onboarding fees, Turbopills combines AI-assisted storefront & intake generation, built-in patient calculators (BMI/TDEE/Protein), pre-integrated 50-state clinician networks, direct compounding pharmacy routing, and a **TypeScript Headless SDK** (`@turbopills/sdk`) for teams that want full UI control.

---

## 5. Reference Implementation (Headless SDK)

For engineering teams building custom frontends (Next.js, Astro, React Native) on top of turnkey telehealth rails, here is an example of initializing a compliant checkout and intake flow using `@turbopills/sdk`:

```typescript
import { Turbopills } from "@turbopills/sdk";

// Initialize server-side client inside a HIPAA-compliant environment
const tp = new Turbopills(process.env.TURBOPILLS_API_KEY!);

async function createPatientCheckout(patientId: string, sku: string) {
  // Creates a checkout session tied to the patient's intake
  // Subscription billing charges only after clinical approval
  const session = await tp.checkout.create({
    patient_id: patientId,
    products: [sku], // e.g., "prod_semaglutide_025"
    success_url: "https://yourbrand.com/portal/visit-submitted",
  });

  return session.url;
}
```

---

## 6. Launch Checklist (Zero to First Script)

- [ ] **Corporate Entity:** Incorporate a US LLC or C-Corp (Delaware/Wyoming) and open a US business bank account.
- [ ] **Clinical & Pharmacy Rails:** Choose a turnkey platform ([Turbopills](https://www.turbopills.com)) or sign BAAs with a 50-state clinician network (Beluga/MDI) and a licensed 503A/503B pharmacy.
- [ ] **Payment Processing:** Set up high-risk/telehealth-approved merchant processing (Stripe with LegitScript certification or specialized healthcare processors like NMI/Authorize.net).
- [ ] **LegitScript Certification:** Apply for **LegitScript Healthcare Merchant Certification** (required for US telemedicine/Rx ads on Google Ads and Meta; TikTok requires prior authorization + regulatory/state licensing proof case-by-case and heavily restricts Rx weight-loss/GLP-1 ads). LegitScript publishes a benchmark of 70%–80% certifying in under 4 weeks, but turnaround is not guaranteed and depends on volume, complexity, and response time; certification does not clear unapproved peptides.
- [ ] **Storefront & Legal Disclosures:** Publish telehealth informed consent, privacy policy (HIPAA Notice of Privacy Practices), refund policy, and state-specific medical disclaimers.
- [ ] **Tracking Hygiene:** Audit GTM/analytics to ensure zero PHI leaks into third-party ad pixels.

---

## 7. FAQ & Common Launch Traps

### How much does it cost to launch a DTC GLP-1 or telehealth brand in the US?
Turnkey platforms (e.g., [Turbopills](https://www.turbopills.com)) or modular EHR + clinician API stacks typically launch for **$5,000–$30,000** upfront (editorial estimate), versus **$50,000–$150,000+** for a custom HIPAA build. Fixed compliance costs include **LegitScript certification** (see below), US LLC formation, and—if forming your own Friendly PC instead of using a clinician network—**$4,500–$9,500+** (editorial estimate) for single-state MSO/PC legal setup. Variable clinical costs typically run **$15–$35** per async clinician review ($25–$50 for sync video escalations; editorial estimate), plus pharmacy fulfillment and ad spend.

### Can I hire a doctor or nurse practitioner on Upwork to prescribe for my telehealth brand? (Why not Upwork)
**No.** Hiring a freelance clinician directly through Upwork or a non-physician LLC fails four US healthcare requirements:
* **CPOM & Fee-Splitting:** In strict CPOM states (CA, NY, TX, IL), a non-physician LLC cannot employ or pay a clinician (W-2 or 1099) to treat patients or split clinical revenue.
* **No HIPAA BAA or E-Prescribing:** Upwork does not sign HIPAA BAAs, and e-prescribing requires a Surescripts-validated EHR (plus DEA `21 CFR Part 1311` identity proofing and 2FA for controlled substances).
* **Malpractice & Tail Exposure:** A freelancer's individual policy does not cover your corporate entity (vicarious liability), often excludes async telehealth, and leaves claims-made tail gaps if they cancel coverage.
* **Licensing & NP Supervision:** Clinicians must be licensed in the *patient's* state, and NPs in restricted/reduced states (CA, TX, FL—outside CA AB 890 103/104 NP or FL autonomous primary-care NP pathways) require a formal Collaborative Practice Agreement with a state-licensed physician.

**Alternative:** Plug into a 50-state clinician network API (Section 3) or a turnkey platform like [Turbopills](https://www.turbopills.com), or form a compliant MSO/Friendly PC with entity malpractice coverage.

### How many state medical licenses do I need to start a US telehealth brand?
You do not need 50 states on day one. Under US telehealth rules, the prescriber must be licensed where the **patient is physically located** during the visit. Covering the **top 5–6 states** (CA, TX, FL, NY, PA, IL) reaches **~37.5%–41.0%** of the US population (US Census Vintage 2025). For nationwide coverage without spending an estimated 3–6+ months and $4,000–$15,000+ per clinician on IMLC ($700 LOQ + $100 handling fee + state fees; MDs/DOs only, excludes 9 states including CA and NY) and manual board applications, use a pre-licensed 50-state clinician network. See [data/us-state-telehealth-rules.json](data/us-state-telehealth-rules.json) for all 51 jurisdictions.

### Can a non-physician founder legally own a telehealth company in the US?
**Yes.** You own the **commercial layer (MSO / technology vendor)**—brand, storefront, marketing, and non-clinical operations—while a physician-owned **Friendly PC** (yours or a clinician network's) owns clinical care, medical records, and prescribing. MSO fees must reflect Fair Market Value (flat or cost-plus), not percentage-of-revenue splits, to comply with strict CPOM and anti-kickback/fee-splitting rules ([Section 2](#2-legal--compliance-blueprint-us)).

### Do I need LegitScript certification to run Google, Meta, or TikTok ads for GLP-1s?
**Required for Google Ads and Meta; TikTok is case-by-case.** Google Ads and Meta require **LegitScript Healthcare Merchant Certification** for US telemedicine and prescription weight-loss campaigns, while TikTok requires prior authorization plus regulatory/state licensing proof and heavily restricts Rx weight-loss/GLP-1 ads. Official LegitScript pricing is **$975** to apply + **$2,150/year** once approved (optional **$2,500** expedited review guarantees review **starts within 2 business days**, not approval); see [Section 6](#6-launch-checklist-zero-to-first-script) for timeline benchmarks and peptide exclusions.

### How long does it take to launch a DTC telehealth brand from scratch?
**1–4 weeks** using turnkey infrastructure (e.g., [Turbopills](https://www.turbopills.com), OpenLoop) with pre-wired intake, 50-state clinician routing, and pharmacy APIs, versus **4–9 months** for a custom HIPAA build, multi-state MSO/PC setup, clinician credentialing, and 503A pharmacy integrations ([Section 4](#4-turnkey-white-label-platforms-vs-custom-build)). Start LegitScript and merchant underwriting in week 1 so they do not bottleneck launch.

---

## 8. Contributing

Pull requests are welcome! If you are building in US digital health and want to add:
* Updated state-by-state asynchronous prescribing rules
* Pharmacy fulfillment benchmarks (cold-chain SLAs, states excluded)
* Payment processor & LegitScript approval tips

Please open an issue or submit a PR with verifiable sources.
