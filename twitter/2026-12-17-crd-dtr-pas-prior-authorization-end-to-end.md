# Twitter Thread

# Post: One Order, Three APIs: Prior Authorization End to End

# Blog URL: https://bytestreams.ai/blog/crd-dtr-pas-prior-authorization-end-to-end/

# Date: 2026-12-17

# Status: DRAFT

# Written with the post, not by scripts/social-gen.js

# ─────────────────────────────────────────────────────────────────────────────

Tweet 1:
Starting January 1, 2027, covered health plans must run a prior authorization API. Most coverage explains the policy. Very little shows what data moves between the systems. So we followed one MRI order through all three steps.

Tweet 2:
1/ CRD. The physician signs the order and the EHR asks the payer: covered? prior auth needed? documentation needed? The answer is written onto the order as three codes. The payer gets 5 seconds in most cases, not the half second CDS Hooks suggests.

Tweet 3:
2/ DTR. The payer sends a form plus logic that finds each answer in the chart by code. Physical therapy recorded in a scanned PDF produces no error. It produces a blank field that a clinician fills in by hand. Pre-fill is only as good as the coding.

Tweet 4:
3/ PAS. The EHR submits the request with the completed form. The payer answers approved, denied or pended. The PAS guide says "the overwhelming majority" of real-time responses today are pended, largely for missing documentation.

Tweet 5:
4/ Where it breaks:

• Payers at different stages (CAQH: 63% of medical plans still developing)
• EHRs that support step 1 but not steps 2 and 3
• Clinical codes mapped to billing codes on the way to X12
• Nobody keeping the log of what the payer answered

Tweet 6:
Measure the share of form questions that fill in automatically. It is a data-quality score for your own chart.

Full post: https://bytestreams.ai/blog/crd-dtr-pas-prior-authorization-end-to-end/ #PriorAuthorization #HealthIT
