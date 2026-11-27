# SolarFix Dadaab

**Verified skills for the people who keep water and power running.**

Built for the ILO Mini-Hackathon, *"Unlocking Displaced Talent: Pathways for Skilled Refugees"* (November 2026).

- **Live prototype:** https://little-hub-of-possibility.lovable.app
- **Pitch deck:** [[LINK]](https://docs.google.com/presentation/d/1uOM7egXjQfU5eKpCK0KxLhBV_8sSxBWV9yKRcGg0Dbk/edit?usp=sharing)
- **Builder:** Abdinasir nuur, dadaab

> Demo prototype. All technicians, repairs and figures shown are sample data. No real partners, statistics or testimonials are included.

---

## The problem

In Dadaab and Garissa, solar pumps, borehole systems, inverters, batteries and shop fridges depend on a small number of skilled technicians. Customers find it hard to know which technician to trust. Meanwhile, skilled refugee and host-community technicians trained in solar work struggle to prove what they can do, so they stay underemployed.

Both sides share one gap: **trust**.

Context:
- UNHCR reports that training in solar electrical work has been facilitated in Dadaab: [UNHCR Kenya Operational Update, October 2024](https://unhcr.org/ke/wp-content/uploads/sites/2/2024/12/UNHCR-Kenya-Operational-Update-October-2024.pdf)
- A February 2026 market study on Dadaab lists solar energy and cold chains among priorities for refugee businesses: [A Thriving Market on Shifting Sands](https://www.technoserve.org/wp-content/uploads/2026/03/A-Thriving-Market-on-Shifting-Sands-Leveraging-Market-Systems-to-Empower-Refugee-Businesses-in-Dadaab_Feb-2026.pdf)

## The solution

SolarFix connects people with verified local technicians and turns real repair work into a portable, verified skills record.

**How it works**
1. A shop, clinic or household requests a repair.
2. The system shows matching technicians nearby.
3. The technician fixes the problem and logs the repair.
4. The customer signs off.
5. The technician's verified profile grows and can be shared by link or QR code.

## How it maps to the hackathon rubric

| Criterion | How SolarFix addresses it |
|---|---|
| **Credential & Skills Verification** | Three layers of proof: a trainer-confirmed certificate, a practical skills test, and customer-signed repairs. Badge levels: Certificate, Tested, Field-proven. Real work becomes the credential when paper records are missing. |
| **Access & Compliance Readiness** | A step-by-step readiness checklist (ID, work authorization, getting paid) and a payment trail in the repair log. Guidance only, not legal advice. |
| **Practical & Market Fit** | Customers include shops, clinics, water committees and households. Mobile-first, low-bandwidth, English and Somali. |
| **Sustainability & Scalability** | Small per-job fee or maintenance subscription. Partners such as trainers and NGOs verify technicians, so it does not need a large central team, and it can repeat in other camps. |
| **Social & SDG Impact** | Supports SDG 8 (decent work), SDG 4 (skills), SDG 10 (reduced inequalities) and SDG 17 (partnerships). |

**Hackathon tracks:** primarily Track 1 (Credential Recognition & Skills Validation), with elements of Track 3 (Local Experience & Professional Networks) and Track 2 (Legal, Regulatory & Financial Access).

## Features

- Request a technician by equipment type, fault, location and urgency
- Technician directory with filters and verified badges
- Technician profiles: certificates, test results, repair history, optional profile photo (with consent)
- Repair log with customer sign-off and payment trail (price, method, reference)
- Partner dashboard for trainers and NGOs to verify certificates and tests
- Work readiness checklist
- English and Somali interface

## Privacy and safety

- Minimal data is collected, with consent.
- No ID numbers, account numbers or document images are stored.
- Profile photos are optional and shown publicly only with consent.
- The readiness checklist is guidance only. Users are directed to confirm with a legal-aid partner.

## Tech stack

Built with Lovable. [Confirm and edit: React, TypeScript, Tailwind CSS, Supabase for database, authentication and storage]

## Running locally

```bash
git clone [REPO URL]
cd [REPO NAME]
npm install
npm run dev
```

Add your own Supabase keys in `.env`:
```
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
```

## Limitations and next steps

- All data in the prototype is sample data. The demand and the verification process still need validation with local technicians, customers and training partners.
- Planned: USSD/SMS access for basic phones, a trainer-partner pilot, and stronger fraud checks on sign-offs.

## License

[Choose a license, for example MIT]
