---
title: "One Order, Three APIs: Prior Authorization End to End"
description: "Follow one MRI order through the CRD, DTR and PAS prior authorization APIs due January 1, 2027: what data moves at each step and where it breaks."
category: "Healthcare Interoperability"
keywords: "prior authorization API, electronic prior authorization, Da Vinci CRD DTR PAS, CMS-0057-F, FHIR prior authorization, Coverage Requirements Discovery, Documentation Templates and Rules, Prior Authorization Support, CDS Hooks, X12 278"
---

Starting January 1, 2027, the health plans covered by CMS's Interoperability and Prior Authorization rule must run a prior authorization API. Most of what has been written about that deadline explains the policy, as [our earlier post](/blog/cms-prior-authorization-going-digital/) did. Very little of it shows what data moves between the systems.

This post follows one order from the clinician's signature to the payer's decision, and names what is sent and what comes back at each step.

## The Prior Authorization API Is Three Exchanges

The [rule](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-prior-authorization-final-rule-cms-0057-f) describes one API with three jobs: say which items and services need prior authorization, identify the documentation required, and take a request and return a decision. CMS recommends an HL7 Da Vinci implementation guide for each job:

- **CRD**, Coverage Requirements Discovery: is prior authorization needed?
- **DTR**, Documentation Templates and Rules: what documentation does the payer want?
- **PAS**, Prior Authorization Support: submit the request and get the answer.

![Diagram of the three prior authorization exchanges between the provider EHR and the payer. The clinician signs an order and the CRD service returns a coverage answer. The DTR app gets a questionnaire package and prefills answers using CQL. PAS submits a Claim bundle and the payer returns a ClaimResponse decision.](/assets/blog/crd-dtr-pas-flow.svg)

Two cautions first. The guides are recommended, not yet required. A [rule proposed in April 2026](https://www.cms.gov/newsroom/fact-sheets/2026-cms-interoperability-standards-prior-authorization-drugs-proposed-rule) would require them from October 1, 2027, and at the time of writing it is still a proposal.

The versions have also moved. The 2024 rule named the 2.0 releases. HL7 published 2.2 releases in March 2026, and [ONC adopted those versions](https://healthit.gov/resources/onc-finalizes-the-adoption-of-certain-health-it-standards-in-the-fy2027-cms-ipps-final-rule/) effective October 1, 2026. This post follows the 2.2 guides. Ask each trading partner which version it runs.

## The Order

A physician orders an MRI of the lumbar spine for a Medicare Advantage patient with low back pain.

Medicare Advantage is covered by the rule, along with Medicaid and CHIP, both fee-for-service and managed care, and qualified health plans on the federal exchanges. Drugs are not covered. The rule excludes them, and the proposal that would add them is the one still pending.

## Step 1: CRD Asks Whether Prior Authorization Is Needed

When the physician signs the order, the EHR calls the payer's CRD service. The call uses [CDS Hooks](https://cds-hooks.hl7.org/2.0/), a standard that lets an EHR ask an outside service for advice at a set point in the workflow. This point is named `order-sign`.

**What goes out:** the draft order as a FHIR ServiceRequest, plus "prefetch" data the payer has said it always needs: the patient, the coverage, the encounter and the ordering practitioner. The EHR also sends a short-lived access token, so the payer can query the chart for anything else.

**What comes back:** older descriptions say the payer returns cards for the clinician to read. In the current guide the coverage answer [is not a card](https://hl7.org/fhir/us/davinci-crd/2.2.1/en/cards.html). It is a "system action" that writes the answer onto the order itself. Abridged:

```json
"extension": [
  { "url": "covered",    "valueCode": "covered" },
  { "url": "pa-needed",  "valueCode": "auth-needed" },
  { "url": "doc-needed", "valueCode": "clinical" }
]
```

Three coded answers: is the service covered, is prior authorization needed, and is documentation needed. The answer also carries an assertion ID that follows the order into the later steps and the eventual claim.

If the payer can approve from what it already has, `pa-needed` comes back as `satisfied` with an authorization number, and the process ends here. Cards remain for optional advice, such as a covered alternative.

**The time budget:** CDS Hooks suggests services answer in about half a second. CRD [gives payers more room](https://hl7.org/fhir/us/davinci-crd/2.2.1/en/foundation.html): 5 seconds in most cases, and 10 seconds when the payer has had no call about that patient in the past day, with the target met 90% of the time. Payers are encouraged to use earlier hooks, such as the start of the encounter, to load coverage rules before the signature.

If the answer misses the window, the EHR may drop the call or process the reply in the background. The clinician is not kept waiting, which means an order can be signed with no answer attached.

## Step 2: DTR Collects the Documentation

Here the answer says clinical documentation is needed, so the EHR starts DTR, either as a built-in function or as a SMART on FHIR app.

**What goes out:** a `$questionnaire-package` request naming the coverage and the order.

**What comes back:** a FHIR Questionnaire, the value sets that define which codes count as an answer, and logic written in CQL (Clinical Quality Language) that says where each answer lives in the chart.

For a lumbar MRI the form might ask how long the symptoms have lasted, what conservative treatment was tried and whether there are neurological findings. The CQL runs against the EHR's FHIR data and fills in what it finds. A person can review and correct the answers. Each one is tagged with its origin: filled automatically, filled and then overridden, or entered by hand.

This is where data quality decides the outcome. The logic finds data by code: a diagnosis by its ICD-10 or SNOMED code, a lab result by its LOINC code, a therapy by its procedure code.

The [DTR guide](https://hl7.org/fhir/us/davinci-dtr/2.2.0/en/specification.html) says pre-population "requires that the information needed be reliably locatable," and that a query returning no results is not a failure. So six weeks of physical therapy recorded in a scanned PDF from another clinic produces no error. It produces a blank field, and a clinician fills it in by hand.

## Step 3: PAS Submits the Request

**What goes out:** a FHIR Bundle posted to the payer's `Claim/$submit` operation. It holds a Claim whose `use` is `preauthorization`, along with the patient, the coverage, the order and the completed QuestionnaireResponse from DTR.

**What happens behind the endpoint:** HIPAA's standard for prior authorization is still the X12 278 transaction. The payer can process the FHIR directly, which HHS has allowed under [enforcement discretion](https://www.cms.gov/initiatives/burden-reduction/overview/interoperability/policies-regulations/cms-interoperability-prior-authorization-final-rule-cms-0057-f) since February 2024. Or an intermediary translates the bundle into a 278, with attachments in an X12 275.

**What comes back:** a ClaimResponse, ideally [within 15 seconds](https://hl7.org/fhir/us/davinci-pas/2.2.1/en/specification.html). Each requested item is approved, denied or pended. Under the CMS rule a denial must carry a specific reason.

Pended is the common case today. The [PAS guide](https://hl7.org/fhir/us/davinci-pas/2.2.1/en/usecases.html) says "the overwhelming majority of real-time responses to PA requests are 'pended'," largely because documentation is missing. That is the gap DTR is meant to close.

A pended request is updated later through a FHIR Subscription. The payer pushes the final response, so the EHR is not left polling. The rule's clocks still apply: seven calendar days for a standard request and 72 hours for an urgent one, in force for most covered payers since January 1, 2026.

## Where It Breaks

- **Payers are at different stages.** The [2025 CAQH Index](https://www.caqh.org/hubfs/CAQH_IndexReport_2025_FHIR%20Report.pdf) found 63% of medical plans still developing FHIR-based prior authorization, with "only 20% of providers currently under development." Commercial employer plans sit outside the rule altogether. Expect to run the API for some payers and a portal for others for some time.
- **An EHR can support one step and not the others.** The deadline binds payers, and each step is a separate capability on the provider side. An EHR that fires the CRD hook but cannot run DTR or build the PAS bundle sends staff back to the portal, only better informed. Ask your vendor about each step, for each payer.
- **The bridge to X12 changes codes.** Providers send clinical codes. The PAS guide makes the intermediary responsible for mapping them to billing codes, SNOMED to ICD-10 for example, and treats everything behind the endpoint as a black box. For imaging, that often includes a benefit manager reviewing on the payer's behalf.
- **Someone has to keep the log.** CRD requires both sides to retain every hook call and response "for access in the event of a dispute." If a payer answers that no authorization is needed and later denies the claim, that log is the evidence. Decide where it lives and who can pull it.

One date moved in the provider's favor. In the [2027 physician fee schedule final rule](https://www.federalregister.gov/documents/2026/11/09/2026-22743/medicare-and-medicaid-programs-cy-2027-payment-policies-under-the-physician-fee-schedule-and-other), the MIPS Electronic Prior Authorization measure became optional for 2027, worth 10 bonus points, and required from 2028.

## What to Measure

Each guide suggests its own metrics ([CRD](https://hl7.org/fhir/us/davinci-crd/2.2.1/en/metrics.html), [DTR](https://hl7.org/fhir/us/davinci-dtr/2.2.0/en/metrics.html), [PAS](https://hl7.org/fhir/us/davinci-pas/2.2.1/en/metrics.html)). The useful ones:

- **CRD:** the share of orders that get a coverage answer, and the share answered within 5 seconds, by payer.
- **DTR:** the percentage of questions filled automatically, the percentage of those a person changed, and the time to complete a form.
- **PAS:** the share of requests that get a final answer on first submission, how long pended requests take to resolve, and the total time from submission to decision.

Add denial reasons, which the CMS rule now requires payers to state.

The pre-fill rate doubles as a data-quality score for your own chart. Take a baseline from today's portal and fax work, before the API arrives, so there is something to compare with.

## Next in This Series

Two follow-up posts go deeper. One covers CRD: the hooks, prefetch and the time budget. The other covers DTR and the data quality that decides what pre-fills.

---

Want to know which of these steps your EHR and your payers can run today? ByteStreams [assesses electronic prior authorization readiness](/healthcare-consulting): your volume, turnaround times, denial reasons and readiness for each submission channel, for a fixed fee. [Book an assessment](/#contact).
