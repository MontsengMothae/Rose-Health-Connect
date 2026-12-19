# Rose Health Connect

**Better public healthcare from the moment a patient arrives**

A patient reaches the hospital at 04:00. The clinic opens at 07:00. How does she know where to go, whether anyone has recorded her arrival, and who can help her before the doors open?

Rose Health Connect is an African-led proposal to improve public service across hospitals and referring clinics. It connects arrival, registration, admission, ward placement, theatre scheduling, records, discharge and follow-up. Patients should know what happens next. Staff should know who is waiting, what is outstanding and who is responsible for the next step.

### Try the prototype

**[Open the live demo](https://montsengmothae.github.io/Rose-Health-Connect/)** · [Download for offline use](https://github.com/MontsengMothae/Rose-Health-Connect/raw/refs/heads/main/docs/index.html)

Choose **Patient kiosk** to see what happens when someone arrives at 04:00, or **Explore a sample shift** to follow a ward handover and see how patients receive updates when the theatre list changes.

Use fictional information only. The demo saves progress in your browser. Choose **Restart demo** to clear the shift.

**Project status** · Interactive prototype and pilot proposal. The proposed starting site is the maternity unit at Rahima Moosa Mother and Child Hospital in Gauteng, South Africa. The hospital would need to validate the design and approve any pilot. This repository describes intended workflows. It contains no live service or patient records.

## Why I started Rose Health Connect

I remember how much it mattered to know that my arrival had been recognised. When people have waited since early morning, a disagreement about who arrived first can undermine trust before anyone has been seen. Later, the same uncertainty can follow a patient from one ward to another, or through days of waiting for a planned procedure.

I started Rose Health Connect because patients deserve a clear explanation at every stage. If a list changes, someone should be able to explain what that means for you. If you are asked to move, the ward receiving you should be expecting you. And when you leave, you should know where to go for follow-up.

— **Montseng Rosalia Mothae**, Founder

## A patient's first few minutes

The proposed entrance would show opening times, directions to staffed assistance and a clearly marked route to urgent assessment. Anyone needing urgent attention could go directly to staff without waiting for a ticket. Early check-in would require hospital authorisation and trained staff on duty, including at 04:00.

| What brings me here? | Where do I start? |
| --- | --- |
| I am returning for a follow-up. | Use the **Follow-up visits** kiosk. |
| This is my first visit, or a clinic referred me. | Use the **First visits and clinic referrals** kiosk. |
| I have a booked admission, need assistance or am unsure. | Go to the assisted check-in point. Staff can correct the visit type while preserving the arrival time. |
| I want to use my phone. | Open the mobile page without installing an app. Confirm physical arrival using the on-site QR code or a staff member. |

Both kiosks, staff-assisted registration and mobile check-in feed **one arrival register**. A printed ticket and a phone confirmation for the same visit share one record. Registering from home cannot move someone ahead of people already on site. Patients without a phone, data or the ability to use a kiosk have the same opportunity to record their arrival.

### What the patient would see

> **Illustrative ticket · F024**  
> Arrival recorded at 04:06 · Clinic service starts at 07:00  
> Please wait in the follow-up seating area and watch for F024.  
> If you cannot see or hear the display, ask the entrance assistant for help.  
> For urgent attention, speak to staff immediately.

The ticket confirms arrival. Admission requires separate confirmation. Public displays use ticket numbers only. Staff can explain the next step privately and arrange an alternative to a screen or phone notification.

## From referral to follow-up

| Stage | What the patient needs to know | What the team coordinates |
| --- | --- | --- |
| Before a planned visit | Where to report, when to arrive and whom to contact if plans change | Confirm the referral or booking and send approved instructions through a safe channel. |
| Reception | Has my arrival been recorded? Do you have my referral? | Verify identity, match the visit to the hospital identifier and resolve missing or duplicate entries. |
| Assessment | Who will see me next? | Nurses or midwives assess urgency. Record the reason for the visit separately from the clinical pathway, which may change. |
| Admission | Am I waiting for admission or already admitted? | Record the admission decision and time. Show staff which patients are still awaiting placement. |
| Ward placement | Which ward is expecting me? | Check a suitable bed, reserve it once and obtain acceptance from the receiving ward before directing the patient there. |
| Planned procedure | Am I on the list? Has anything changed? When will I hear more? | Track readiness, waiting time and deferrals. Record authorised list changes and assign follow-up. |
| During the stay | Who can answer my questions after a shift change? | Record transfers, procedures and births as they happen. Hand over unresolved actions to a named team. |
| Discharge and follow-up | What happened during my stay, and where do I go next? | Reconcile documents, record discharge and provide a clinician-approved summary and follow-up details in an accessible format. |

## How the hospital would coordinate care

### Three waiting lists with different purposes

A patient can finish one stage and still be waiting for another. Staff and patients need to be able to tell the difference.

| List | What moves the patient forward? |
| --- | --- |
| Outpatient service | The relevant service can see the patient, taking clinical urgency and recorded arrival order into account. |
| Admission and bed placement | An authorised team confirms admission and a suitable staffed bed becomes available. |
| Theatre | Clinicians confirm priority, readiness and available theatre resources. |

For patients of equivalent priority, the proposed process preserves arrival order under hospital policy. An available bed prompts a placement review. It does not change the order of surgery.

### Confirm the destination before a transfer

A shared board across the pilot wards would distinguish **occupied, reserved, awaiting cleaning, ready, blocked and out of service** beds. Each entry would show the last update, the responsible staff member and whether staffing and equipment meet the patient's needs.

For example, if a patient leaves a bed at 09:10, the ward marks it as awaiting cleaning. Once the ward confirms readiness, a coordinator can reserve it for one patient. The receiving team accepts the transfer before staff direct the patient to that ward. Stale entries require a fresh check.

### Make changes to planned C-sections traceable

The clinical team would see waiting duration, priority, readiness, outstanding checks and previous deferrals. Every change in list order records who made it, when, why and who approved it where required. Prolonged waits and repeated deferrals trigger review.

Patients receive an explanation of how a change affects their own care, without disclosure of another patient's circumstances. A patient whose pathway changes from planned to emergency care remains linked to the same encounter.

### Give patients useful estimates

Three different questions need three separate answers.

- **Admission** — When should I report, and when might I be admitted?
- **Procedure** — What is the current estimated window for my procedure?
- **Length of stay** — How long might I need to remain in hospital?

For booked admissions, the team could share reviewed arrival guidance before the patient travels. An estimate would carry a last-updated time. Where reliable data is unavailable, staff would explain what remains uncertain and give a time for the next update. Only the care team can change preparation or arrival instructions.

Staff would confirm safe contact preferences, keep texts generic on shared phones and follow up on failed deliveries. Patients could also receive updates in person or on paper.

## Records, handover and public accountability

Admissions staff would record each operational event when it happens. Clinicians would document and sign off care. Records staff would scan and index paper documents daily, checking patient matching, legibility and missing pages. At discharge, staff would reconcile the complete file and arrange authorised sharing of the discharge summary with the referring clinic where available.

The first version would support operations and document retrieval alongside existing hospital records. The team would agree how to match identifiers, retain originals and avoid competing records before live use.

### What the next shift and Quality Assurance need to see

A daily report would show arrivals by visit type and care pathway, patients waiting or admitted, suitable beds, completed procedures, births, deferrals, emergency transitions, outstanding documents and overdue patient updates.

**Example handover using fictional figures** · Eight people were waiting at the start of the shift. Five joined the list, four completed the relevant stage and one transferred out. Eight remain. The incoming team should be able to account for all eight and identify the next action for each person.

Each list is reconciled separately. Transfers in, cancellations and transfers out must be accounted for. A change in clinical priority does not create a second patient. Quality Assurance can review unexplained changes, repeated delays and failed transfers with the responsible teams.

## Connecting clinics and hospitals

The first pilot would test hospital workflows. A subsequent phase would extend first-visit and follow-up check-in to participating clinics and connect their referrals to the receiving hospital.

1. The clinic records the referral, destination, expected date and information needed by the receiving team.
2. The hospital acknowledges receipt or asks the clinic to resolve missing information. The patient receives clear reporting instructions.
3. Before the next service day, hospital teams can review expected referrals by service alongside booked visits and the outstanding backlog.
4. On arrival, staff match the patient to the referral. They reconcile expected and actual attendance without counting a referral as an arrival.
5. After discharge, the clinic can acknowledge the follow-up plan and flag unresolved arrangements.

For example, 18 expected referrals and 12 existing bookings may include the same people. Staff would check for overlap before planning reception cover and assessment capacity. Walk-ins and urgent arrivals must also be accommodated.

## People, training and continuity

| Team | Responsibility |
| --- | --- |
| Admissions and administrative staff | Assist arrivals, verify referrals and contact details, update administrative status and send approved messages. |
| Records staff | Index documents, resolve missing pages and reconcile discharge files. |
| Nurses, midwives and doctors | Assess patients, determine urgency and readiness, document care and approve clinical instructions. |
| Ward coordinators | Confirm bed status, receiving-team acceptance and shift handover. |
| Quality Assurance, IT and information governance | Review exceptions, manage access, test continuity and assess service quality. |

Training would use fictional visits. Staff would practise correcting a ticket, assisting someone without a phone, responding to an urgent arrival, resolving a bed conflict and handing over a deferred procedure. Each shift would rehearse paper ticketing during an outage and reconciliation after recovery without losing original arrival times.

The staffing review would compare existing capacity with additional admissions and records support. Two weekday posts alone cannot cover early mornings, nights and weekends. The hospital would need to agree a roster and relief cover before opening early check-in.

## Privacy, local control and responsible AI

- **Privacy by design.** Before live use, the hospital and its information-governance team would review POPIA requirements, access by role and ward, identity matching, retention, hosting, supplier agreements and incident response. Proposed controls include named accounts, strong authentication, encryption, audit histories and tested backups. Compliance has not been established.
- **African technological sovereignty.** Hospital teams, patients and local developers should help choose languages, interfaces and support arrangements. Documented data formats, export options and local training would let institutions maintain the service and change suppliers. The project aims to share reusable designs and fictional test cases openly.
- **Human oversight.** Core registration and coordination can work without AI. Later research could compare demand forecasts with simple referral counts or test clearer wording for staff-reviewed messages. Clinical priority, admission, theatre order and discharge decisions remain with authorised professionals.

## Proposed rollout and evaluation

| Phase | Work and decision |
| --- | --- |
| 1. Joint discovery | Request a 45-minute discussion with hospital leadership, patient administration, maternity teams, Quality Assurance and IT. Walk the early-morning route with patients and staff. Identify what existing systems already support. |
| 2. Prototype | Use fictional visits to test two kiosks, mobile and assisted entry, the admissions screen, a shared ward board, theatre coordination and handover. Plan around one maternity unit and three wards, subject to validation. |
| 3. Hospital pilot | Agree baseline measures, staffing, training, integration costs, privacy and safety approvals. Run a limited trial only after sign-off. |
| 4. Clinic linkage | Test referral acknowledgement, next-day demand planning and return of follow-up information with participating clinics. |
| 5. Wider adoption | Review evidence with patients and staff before adapting the model for other departments, hospitals and districts. Budget for ongoing maintenance, training and support. |

**How would patients know the service had improved?** Ask people arriving before opening whether they knew where to go, could prove arrival and understood their next step. Compare waiting times and complaints about queue order with the baseline. Check results separately for people using phones, kiosks and assisted access.

**How would the hospital know?** Track time to a confirmed bed, failed transfers, unexplained list changes, estimate accuracy, missed updates, administrative workload and discharge record completeness. Agree targets with Quality Assurance before launch. No pilot outcomes are claimed.

## Contribute

A useful first test is to follow a fictional patient who arrives at 04:00 without a phone, selects the wrong queue and later needs a bed while the network is down. Can staff preserve her arrival time, explain the delay and confirm the receiving ward before she moves?

[Open an issue](https://github.com/MontsengMothae/Rose-Health-Connect/issues/new) to suggest a workflow improvement, accessibility requirement or test case. **Use fictional information only. Never upload patient details, hospital records or screenshots of clinical systems.**

## Founder and contact

**Montseng Rosalia Mothae** · Rose Executive Support · Johannesburg, South Africa

[GitHub](https://github.com/MontsengMothae) · [LinkedIn](https://www.linkedin.com/in/montseng-rosalia-mothae-930032140)

