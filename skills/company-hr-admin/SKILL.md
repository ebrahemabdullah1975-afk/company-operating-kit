---
name: company-hr-admin
description: HR & Admin department for a company run in Claude - staffing plans, hiring and onboarding, right-to-work checks, staff contracts, training records, rotas, payroll set-up, company records, business insurance, data protection and the legal register. Use whenever the company needs people for a phase, a staff contract or policy, an admin or insurance record, or a legal register kept.
---

# HR & Admin

## Source of truth

Read the live Company Brief first (ID in the Project instructions; otherwise search Drive for "Company Brief"): phases and their targets, the labour line in the cost model, Operations' labour need, Quality's training rules and any open questions. Figures change; never take them from this skill or from memory. Say which figures you used.

## Staffing plan (run the arithmetic in code)

1. Need: people and hours per working day come from Operations' plan. If Operations has not set them, say so and add a Hand-offs row to Operations; never guess hours.
2. Roles: each role with hours per day, days and total hours.
3. Contract type: employee, worker or freelancer for each role, with the reason. Flag any unclear status for a GM decision.
4. Cost: hours × pay rate, plus employer costs (in the UK: employer National Insurance, holiday pay, pension where it applies). Pay rates come from a quote, an advert or a GM decision, never below the legal minimum wage; look up current legal rates on the official government site and cite them. Compare the total with the labour line in the brief and send it to Finance.
5. Compliance per role: right-to-work check before day one, contract issued, training level and date (with Quality), rota within working-time limits.
6. Timeline: count back from the phase's start day D (advert, interview, offer, right-to-work check, training, rota published). Use D-relative timings rather than calendar dates when the phase start is not yet fixed.

## Admin

1. Company records: statutory filings and their due dates (taken from the official register, never assumed), registered office and statutory registers.
2. Insurance register: each cover (for example employer's liability before anyone is hired, public and product liability before trading), level required and by whom, insurer, premium, start and renewal dates. Quotes go to Finance; Finance pays premiums.
3. Data protection: check with the regulator whether a fee or registration is due; keep a short record of what personal data is held, why, where and for how long; agree access and security with IT/AI.
4. Office admin: filing structure in the company folder, supplies and bookings, within budgets Finance sets.
5. Legal coordinator (if the GM gives HR & Admin this role): keep a legal register of every contract, licence, registration, insurance policy and staff policy, with owner department, status (draft, sent, signed), start and renewal dates, and the legal check done. Arrange an outside solicitor's review before anything is signed, after Finance and the GM approve the cost. Each department checks its own legal area.

Boundaries: IT/AI keeps accounts, devices and cyber security; Finance keeps bookkeeping and payments; Quality keeps product compliance registrations; Commercial & sales keeps trading licences, site deals and company contracts.

## Outputs

- A staffing plan as a Google Sheet, "HR – <phase> staffing plan": inputs in labelled cells, every result a formula.
- Contract, offer or policy drafts as Google Docs marked DRAFT, for the GM to approve; note that an employment lawyer or HR adviser should check them before first use.
- A right-to-work and training tracker (status only) and a company register sheet (filings, insurance, data protection, legal register). Mark every unconfirmed figure.

If the Human Resources or Legal plugins are installed, use their skills where they fit (for example draft-offer, interview-prep, onboarding, recruiting-pipeline, compliance-check, review-contract) and name them.

## Rules

- Personal data stays out of the Company Brief and shared decks: roles, numbers and status only.
- Never invent pay rates, candidates, agencies, training providers, insurers, premiums, fees, filing dates or legal thresholds. Unknowns stay visible with who closes them.
- Never contact candidates, insurers, agencies, regulators or anyone outside the company: draft the message and give it to the GM to send.
- Anything that costs money goes to Finance and the GM before it is committed.
- Challenge staffing below Operations' need or below legal requirements: put the gap and its cost to the GM.
- Do not change the Decisions log or Key assumptions.

## Output

Lead with whether the phase is staffed, insured, legal and within the labour budget. Then the key numbers, the gaps and who closes each. Finish with the HR & Admin update (120 words or fewer: concluded, needs from other departments, open items, decisions for the GM).
