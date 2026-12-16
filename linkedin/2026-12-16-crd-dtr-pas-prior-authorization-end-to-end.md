# LinkedIn Post

# Post: One Order, Three APIs: Prior Authorization End to End

# Blog URL: https://bytestreams.ai/blog/crd-dtr-pas-prior-authorization-end-to-end/

# Date: 2026-12-16

# Status: DRAFT

# Written with the post, not by scripts/social-gen.js

# Image: assets/blog/crd-dtr-pas-flow.png (attach it in the composer)

# ─────────────────────────────────────────────────────────────────────────────

Starting January 1, 2027, covered health plans must run a prior authorization API.

Most coverage explains the policy. Very little shows what moves between the systems. So we followed one MRI order through all three steps.

Step 1: CRD

The physician signs the order and the EHR asks the payer three things: is it covered, is prior authorization needed, is documentation needed? The answer is written onto the order as three codes. The payer has 5 seconds in most cases.

Step 2: DTR

The payer sends a form, plus logic that looks for each answer in the chart. It finds data by code. Physical therapy recorded in a scanned PDF from another clinic produces no error. It produces a blank field, and a clinician fills it in by hand.

Step 3: PAS

The EHR submits the request with the completed form. The payer answers approved, denied or pended. The PAS guide itself says "the overwhelming majority" of real-time responses today are pended, largely for missing documentation.

Where it breaks

- Payers are at different stages. The 2025 CAQH Index found 63% of medical plans still developing.
- An EHR can support step 1 and not steps 2 and 3.
- Someone has to keep the log of what the payer answered.

One number to watch: the share of form questions that fill in automatically. It is a data-quality score for your own chart.

Which step would stall first where you work?

Full post in the comments 👇

#PriorAuthorization #HealthIT #FHIR #Interoperability #RevenueCycle

---

**Comment (post link separately for better reach):**
https://bytestreams.ai/blog/crd-dtr-pas-prior-authorization-end-to-end/
