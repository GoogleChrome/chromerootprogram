# Phased-In Requirements for Phase 2 MTC CA Operators (DRAFT GUIDANCE)

## 

*\> \[\!IMPORTANT\]*  
*\> The contents of this page reflect draft guidance that the Chrome Quantum-resistant Root Program (CQRP) is finalizing. This draft is not final, is not in effect, and does not modify the CQRP Policy. It is being posted publicly only to solicit feedback, and it may change before a final version is published.*  
*\>*  
*\> Feedback can be sent to chrome-quantum-resistant-root-program \[at\] google \[dot\] com.*  
*\>*  
*\> This draft was last updated on December 18, 2026\.*

## **Purpose**

This page lists the requirements of the [Chrome Quantum-resistant Root Program (CQRP) Policy](https://googlechrome.github.io/chromerootprogram/cqrp/policy/) that are being phased in for Phase 2 operators rather than applied in full from the outset, along with the compensating controls that apply in the meantime. Each phase-in is narrow, limited in duration, and available **only** to Phase 2 operators. All other requirements of the CQRP Policy continue to apply in full.

For the purposes of this page, a "Phase 2 operator" is an organization that meets the initial eligibility restrictions described in Section 1.1. ("Eligibility") of the CQRP Policy. A "phase-in" is one of the arrangements listed on this page, under which a requirement of the CQRP Policy applies in full from a later date and compensating controls apply until then. Capitalized terms and the key words "MUST", "SHOULD", "RECOMMENDED", and "MAY" are to be interpreted as described in the CQRP Policy.

## **Background**

Chrome [announced](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) a three-phase plan for Merkle Tree Certificates (MTCs) in February 2026:

* **Phase 1 (complete):** Chrome experimented with MTCs on live traffic. During this time, the CQRP published several draft versions of the CQRP Policy in preparation for launch.  
* **Phase 2 (applications expected in Q1 2027):** Certificate Transparency (CT) Log operators with at least one "usable" log in Chrome before February 1, 2026 may apply for inclusion in the Chrome Quantum-resistant Root Store (CQRS) as MTC CA Operators.  
* **Phase 3 (targeted for 2027H2, or earlier as deployment experience matures):** A future version update to the CQRP Policy will open applications beyond the initial Phase 2 group. See "Preparing for Phase 3" below for steps organizations can take today.

This page does not replace or restate the CQRP Policy, which continues to apply in full except where a phase-in described below states otherwise.

## **Urgency and Rationale**

Recent advances in cryptanalysis have increased the urgency of moving the web to post-quantum cryptography. While stronger classical algorithms provide an interim safeguard, they do not protect against a cryptographically relevant quantum computer or further advances that risk classical cryptography.

Chrome believes that [accelerating](https://blog.google/security/keeping-https-connections-safe-in-chrome/) its plans to launch MTCs offers the best path to provide quantum-resistant authentication. Until MTCs are available, website operators have no means of offering Chrome users quantum-resistant authentication using a trusted-by-default certificate, because Chrome is not adding post-quantum X.509 certificates to the Chrome Root Store. 

The CQRP Policy was written for a longer, gradual launch timeline. Some requirements depend on products and certifications with long vendor or validation lead times, such as hardware security modules (HSMs) with a certified ML-DSA implementation, and others on artifacts and engineering milestones that cannot reasonably be completed on an accelerated timeline. Requiring full conformance from the outset would delay quantum-resistant certificates for Chrome users.

The CQRP is now planning to phase in some requirements to support this accelerated launch, and with a focus on minimizing overall risk to Chrome users. A phase-in does not diminish the importance of the requirement it applies to. Until that requirement applies in full, an assurance the CQRP Policy intends to provide is not fully in place, which is why each phase-in is paired with compensating controls. For a limited period, the CQRP considers the risk to Chrome users of delaying quantum-resistant authentication to outweigh the risk introduced by these phase-ins. Factors that are significant to this determination include:

* **Unchanged transparency guarantees:** Every Subscriber certificate trusted by Chrome continues to require inclusion in a public issuance log that has been independently verified by a Mirroring Cosigner not operated by or affiliated with the MTC CA Operator.  
* **Demonstrated operational experience:** Phase 2 operators have already demonstrated the operational maturity and high-availability infrastructure required to run global security services that underpin default TLS connections in Chrome.  
* **Limited exposure:** Compensating controls narrow the duration and scope of any risk introduced while a requirement is being phased in. For example, keys relying on a hardware phase-in are trusted for a shortened period as detailed under "Phased-In Requirements and Compensating Controls" below.

## **Scope: Phase 2 Operators Only**

Phase-ins are available only to organizations that meet the initial eligibility restrictions described in Section 1.1. ("Eligibility") of the CQRP Policy. These restrictions were announced in February 2026 and are not modified by this page. A phase-in changes when a specific requirement applies in full to an eligible operator. It does not expand the set of organizations eligible to apply.

Phase 2 starts with experienced CT Log operators because running an MTC CA takes more than running a traditional CA. Alongside issuing certificates, each operator has to keep a public issuance log and a Mirroring Cosigner running reliably, and traditional CA experience alone does not show an organization is ready for that work. Even though multiple independent Mirroring Cosigners copy and cosign each operator's issuance log, that operator is still the issuer of the certificates in it. An outage or compliance failure in that log affects the issuing CA directly, and another operator's log cannot simply step in. 

Because every MTC CA in the CQRS can issue certificates trusted by default in Chrome, the interim risk of a phase-in grows with the number of operators relying on it. Keeping Phase 2 to a fixed initial cohort, defined by objective criteria announced in February 2026 before the decision to accelerate launch, limits that risk and reduces disruption during early specification and policy updates. Broad participation from qualified CA Owners remains the goal, and the CQRP recognizes that organizations outside Phase 2 face the same urgency. Phase 2 is strictly the starting cohort; eligibility expands in Phase 3 (targeted for 2027H2, or earlier as deployment experience matures), once additional operators can meet the CQRP Policy in full.

**Accordingly:**

* Phase 2 eligibility remains limited to organizations meeting Section 1.1 of the CQRP Policy, and Chrome is not accepting requests to expand it. The existence of these phase-ins does not establish eligibility for any organization, and does not constitute grounds for such a request.  
* Phase-ins are not available to organizations that are not Phase 2 operators, and operator-specific phase-ins will not be offered.  
* These phase-ins do not establish a precedent for Phase 3, future versions of the CQRP Policy, or any other Chrome policy.  
* These phase-ins are temporary, end on or before July 1, 2027 (aside from the Phase-in 5 key wind-down), and close to new requests no later than when the CQRP begins accepting Phase 3 CA Cosigner inclusion requests for review. They will not be available to organizations applying for inclusion in Phase 3\.

Organizations outside Phase 2 **can still build a meaningful operational record ahead of Phase 3**. Reliable, consistent participation in Chrome's [MTC Testing and Validation Trust Store](https://googlechrome.github.io/chromerootprogram/cqrp/testing/), including operating a Mirroring Cosigner, may be considered when the CQRP prioritizes Phase 3 inclusion requests. Participation alone does not establish eligibility, and does not entitle an organization to inclusion or to any particular order of request review. See "Preparing for Phase 3" below for concrete ways to prepare now.

## **Phased-In Requirements and Compensating Controls**

The requirements being phased in are limited to those listed below. Any changes to this list will be published on this page and will apply equally to all Phase 2 operators. The CQRP reserves the right to narrow, withdraw, or stop accepting new reliance on any phase-in at its sole discretion to protect Chrome users or align with the transition to Phase 3\. The existence of a phase-in does not entitle an operator to its continued availability.

An operator relying on a phase-in MUST identify each such phase-in in its public inclusion request (except where noted for CQRP-initiated adjustments). Each phase-in ends on the date stated below, from which the operator MUST meet the underlying requirement in full, subject only to the wind-down period (ending no later than December 31, 2027\) for hardware-phased-in keys accepted under “Phase-in 5” before July 1, 2027\. If the CQRP begins accepting Phase 3 CA Cosigner inclusion requests for review before July 1, 2027, it will not accept new Phase 2 inclusion requests relying on these phase-ins, or new CA Cosigner Key submissions relying on Phase-in 5 or Phase-in 6, on or after that date. Operators whose inclusion requests were already submitted before that date may continue relying on these phase-ins through their stated end dates, other than for new key submissions under Phase-in 5 or Phase-in 6 (unless a phase-in is narrowed or withdrawn earlier to protect Chrome users).

Operating within the bounds of a phase-in, including all of its compensating controls, is not considered a failure to meet the CQRP Policy. Failure to meet a compensating control for a phase-in an operator relies upon, or any other failure to meet the commitments of the CQRP Policy, is handled under Section 2.7.3 ("Publicly Reporting on Incidents") (or Section 3 for Mirroring Operator obligations).

### **Phase-in 1: Mirroring Cosigner promotion and CA Cosigner Key additions**

**Policy requirement:** Section 3.3 ("Mirroring Cosigner States") sets a minimum 30-calendar-day Candidate monitoring period and a minimum 70-calendar-day propagation period before a Mirroring Cosigner is Usable. Section 2.6.3 ("CA Cosigner Key Lifecycle and Rotation") targets key additions for the 15th day of January, April, July, and October.

**Phase-in:** Before July 1, 2027, the CQRP may:

* promote a Mirroring Cosigner from Candidate to Qualified after a monitoring period shorter than 30 calendar days;  
* promote a Mirroring Cosigner from Qualified to Usable after a propagation period shorter than 70 calendar days, once Chrome confirms sufficient client propagation; and  
* add CA Cosigner Keys to the CQRS outside the quarterly schedule and 30-calendar-day advance notice window in Section 2.6.3.

The CQRP makes these adjustments at its discretion, applying consistent operational readiness and propagation criteria across operators. All other requirements of Sections 3.3 and 2.6.3 remain unchanged. Following an Accepted inclusion determination, the CQRP will target adding an operator's CA Cosigner Keys to cosigners.json within 72 hours, without guaranteeing distribution timelines.

**Ends:** July 1, 2027\. A Mirroring Cosigner that enters the Candidate state, or a CA Cosigner Key request submitted, on or after July 1, 2027 follows the timelines in Sections 3.3 and 2.6.3 in full (except for off-cycle CQRS updates to rotate off keys accepted under Phase-in 5, which remain available through December 31, 2027).

**Compensating controls:**

* A Mirroring Cosigner is only promoted early if it has met every requirement of Section 3.2 ("Mirroring Cosigner Operations") throughout its Candidate period.  
* The CQRP may extend either period for any Mirroring Cosigner.  
* Operators do not need to disclose these CQRP-initiated adjustments in their inclusion requests. All resulting state transitions and key additions remain publicly visible in cosigners.json.

### **Phase-in 2: Responding to cosigners.json changes**

**Policy requirement:** Section 2.5.1.2 ("Issuance Log Mirroring and Continuity"): MTC CA Operators "SHOULD incorporate such changes into their active submission configurations within 24 hours of publication, and MUST do so within 72 hours of publication."

**Phase-in:** Before July 1, 2027, MTC CA Operators SHOULD incorporate changes within 24 hours of publication, and MUST do so within 14 calendar days. The timelines for Mirroring Cosigners in Section 3.2.2 ("Log Discovery and Synchronization") remain unchanged.

**Ends:** July 1, 2027\. Changes published on or after July 1, 2027 MUST be incorporated within 72 hours of publication.

**Compensating controls:**

* The operator MUST retrieve cosigners.json at least once every 24 hours.  
* When the CQRP sends a written request to the operator's disclosed contact address asking it to incorporate a specific version of cosigners.json, the operator MUST acknowledge the request within 24 hours and incorporate that version within 72 hours of the request. The CQRP expects to make such a request only when a prompt response is needed, for example when a Mirroring Cosigner enters the Candidate state under Phase-in 1\.

### **Phase-in 3: CP/CPS detail**

**Policy requirement:** Section 2.3.2 ("MTC CA Operator Policies"): for every applicable requirement, the combined CP/CPS MUST "contain sufficient CA-specific detail to allow a technically competent reviewer to understand how the operator implements applicable controls." It also "MUST NOT simply copy, paraphrase, or restate the requirements as a substitute for describing the CA's actual implementation."

**Phase-in:** Before July 1, 2027, these two requirements apply only to the sections of the combined CP/CPS that describe a practice specific to MTC issuance. These include Section 1.1 of the combined CP/CPS, CA Cosigner Key generation and protection, the certificate and CRL profiles, and issuance log and Mirroring Cosigner operations.

Every other section MAY follow existing Baseline Requirements CP/CPS conventions rather than the additional CA-specific detail requirements of Section 2.3.2. Where an operator maintains a CP/CPS for a CA included in the Chrome Root Store, accurate text MAY be carried over from that document.

All other requirements of Section 2.3.2 apply in full.

**Ends:** July 1, 2027\. On or before that date, the operator MUST publish a combined CP/CPS that meets Section 2.3.2 in full.

**Compensating controls:**

* The combined CP/CPS MUST identify each section that relies on this phase-in. Where text is carried over from another CP/CPS, it MUST identify that document and its version.  
* For those sections, the operator MUST provide the additional CA-specific implementation detail to the CQRP within 7 calendar days of a request, rather than the 14 calendar days in Section 2.7.2 ("Timely and Transparent Communications").  
* The combined CP/CPS remains a binding commitment. A failure to follow it remains a publicly reportable incident.

### **Phase-in 4: Issuance log availability**

**Policy requirement (UPDATED):** Section 2.5.1.4 ("Service Availability and Reporting"): each log endpoint MUST maintain a request success rate of at least 99.5% \[*previously 99.9%*\] evaluated over any 72-hour period, and at least 99.0% evaluated over any rolling 30-calendar-day period. A failure to meet either requirement requires a public incident report.

**Phase-in:** Before July 1, 2027, each issuance log endpoint MUST maintain a request success rate of at least 99.5%, and SHOULD maintain a request success rate of at least 99.9%, evaluated over any 72-hour period. The 30-calendar-day requirement is unchanged, and Planned Maintenance still does not exempt issuance log read endpoints from either requirement. A failure to meet the 99.5% requirement is reported using the notification and post-mortem process that Section 3.2.5 ("Service Availability and Reporting") describes for Mirroring Operators, rather than as a formal incident report under Section 2.7.3 ("Publicly Reporting on Incidents"). CQRP Policy Version 1.1.0 is expected to adopt the same 72-hour thresholds in Section 2.5.1.4.

**Ends:** July 1, 2027\. Any failure to meet the 72-hour requirement in Section 2.5.1.4 on or after July 1, 2027 is a publicly reportable incident under Section 2.7.3.

**Compensating controls:**

* The operator MUST notify the public mtcs \[at\] chromium \[dot\] org mailing list within 1 calendar day of becoming aware of a failure to meet the 99.5% requirement, and MUST submit a post-mortem report within 14 calendar days of service being sufficiently restored.  
* A failure to meet the 30-calendar-day requirement remains a publicly reportable incident.  
* Three or more separate outage or degradation events causing an issuance log endpoint to fail the 99.5% requirement within any rolling 90-calendar-day period are, together, a publicly reportable incident under Section 2.7.3.

### **Phase-in 5: CA Cosigner Key hardware**

**Policy requirement:** Section 2.6.1 ("CA Cosigner Key Generation") requires CA Cosigner private keys to be generated, maintained, and used within an HSM validated to FIPS 140-3 Level 3 or Common Criteria (CC) EAL 4+ (or higher). Where full NIST Cryptographic Module Validation Program (CMVP) certification for ML-DSA and ML-KEM is not yet available, the underlying hardware module must still hold FIPS 140-3 Level 3 (or CC EAL 4+ or higher) validation and its ML-DSA and ML-KEM implementation must hold NIST Cryptographic Algorithm Validation Program (CAVP) certification. Section 2.6.3 ("CA Cosigner Key Lifecycle and Rotation") targets key additions and removals for the 15th day of January, April, July, and October with 30 calendar days' advance notice.

**Phase-in:** Before July 1, 2027, an operator MAY generate, maintain, and operate CA Cosigner private keys within one of the following hardware boundaries, using a dedicated HSM (not a software enclave or CPU Trusted Execution Environment), with NIST CAVP certification for ML-DSA (and, where used, ML-KEM) RECOMMENDED instead of required:

* an on-premises HSM holding a valid FIPS 140-3 Level 3 (or Common Criteria EAL 4+ or higher) certification running vendor-released ML-DSA firmware while NIST CAVP certification is pending; or  
* an on-premises HSM whose cryptographic module is listed on NIST's CMVP Implementation Under Test (IUT) list (in active testing at an accredited lab) or Modules In Process (MIP) list (lab testing complete and awaiting NIST review), or an equivalent Common Criteria evaluation list, for FIPS 140-3 Level 3 (or Common Criteria EAL 4+ or higher).

Plaintext key material MUST NOT exist outside the HSM boundary under any circumstance. All other requirements of Section 2.6.1 apply in full.

Through December 31, 2027, the CQRP may process off-cycle CA Cosigner Key additions and Key Sunset or removal requests outside the quarterly schedule and 30-calendar-day advance notice window in Section 2.6.3 solely to rotate off keys accepted under this phase-in before July 1, 2027\.

**Ends:** July 1, 2027\. No new CA Cosigner Keys relying on this phase-in will be accepted on or after July 1, 2027\. Keys relying on a hardware boundary under this phase-in may be used for new issuance only until their Key Sunset Date (no later than December 31, 2027), and off-cycle CQRS updates to rotate off those keys remain available through that date. The CQRP will periodically review these dates against the validation status of the modules operators have disclosed, and will publish any change on this page.

**Compensating controls:**

* For any CA Cosigner Key relying on a hardware boundary under this phase-in, Chrome will apply a Key Sunset Date no later than December 31, 2027, after which the key cannot be used for new issuance. Previously issued, time-valid Subscriber certificates remain trusted only until natural expiry.  
* The operator MUST disclose in its public inclusion request and Repository which CA Cosigner Keys rely on a hardware boundary under this phase-in, the HSM vendor, model, and firmware version, and current public evidence of the HSM's validation or testing status (FIPS 140-3, Common Criteria, CMVP IUT/MIP listing, or NIST CAVP). The operator MUST keep that evidence current and notify the CQRP within 7 calendar days of any status change. If NIST or an equivalent Common Criteria body denies or withdraws validation for an IUT or MIP module, the operator MUST immediately cease issuing new Subscriber certificates under affected keys if the action reflects a security vulnerability, and in all cases cease issuing and initiate rotation to compliant HSMs within 30 calendar days.  
* Where the HSM supports publicly verifiable cryptographic key attestation for ML-DSA, the operator SHOULD publish the attestation artifact and verification instructions in its Repository. In all cases, the Qualified Auditor's key generation ceremony report MUST explicitly attest that each key was natively generated within the HSM and cannot be exported in plaintext.  
* Within 30 calendar days of deploying compliant HSM hardware and firmware (and in time to complete transition before a phased-in key's Key Sunset Date), the operator MUST generate replacement CA Cosigner Keys meeting Section 2.6.1 in full and submit an off-cycle request to add them to the CQRS. Once the replacement keys are included and usable for issuance, the operator MUST migrate Subscriber issuance to the replacement keys and notify mtcs \[at\] chromium \[dot\] org to apply a Key Sunset Date under Section 2.6.3 so previously issued time-valid Subscriber certificates remain trusted until natural expiry before the phased-in keys are removed.

### **Phase-in 6: Deferred Qualified Auditor ceremony attestation**

**Policy requirement:** Section 2.6.1 ("CA Cosigner Key Generation") requires MTC CA Operators to collect written key generation ceremony evidence from a Qualified Auditor and host it in the operator's Repository. Section 2.1.1 ("Disclosures Manifest") and Section 2.3.2 ("MTC CA Operator Policies") require linking that report from mtc-disclosures.json and Section 1.1 of the combined CP/CPS.

**Phase-in:** Before July 1, 2027, for any CA Cosigner Key submitted for inclusion (whether using a hardware boundary under Phase-in 5 or an HSM that meets Section 2.6.1 in full), the Qualified Auditor's written key generation ceremony attestation MAY be published in the operator's Repository after inclusion, provided the operator meets the compensating controls below and publishes the attestation on or before July 1, 2027\. All other requirements of Section 2.6.1 apply in full.

**Ends:** July 1, 2027\. No new CA Cosigner Key relying on this phase-in will be accepted on or after July 1, 2027, and every deferred Qualified Auditor ceremony attestation MUST be published in the operator's Repository on or before July 1, 2027\.

**Compensating controls:**

* The operator MUST produce a continuous, unedited recording of the full key generation ceremony sufficient for Qualified Auditor review under Baseline Requirements Section 6.1.1.1, and MUST confirm with its engaged Qualified Auditor before the ceremony that its recording setup will satisfy that review. The recording MUST include: (1) direct, legible screen capture (with visible timestamps) showing all commands entered, HSM invocations, configuration and key-attribute outputs (including firmware version, approved mode, and non-exportability), and the resulting SubjectPublicKeyInfo (SPKI) hash; (2) audio and video of the Trusted Role participants executing the ceremony and any multi-person authorization steps (whether colocated with the HSM or administering it remotely); and (3) video of the physical environment and hardware for any physical ceremony steps, including HSM initialization and tamper-evident handling of offline Reserve keys or backup materials.  
* With its inclusion request, the operator MUST submit and publish in its Repository: (1) the Key Generation Script; (2) a ceremony transcript signed by the Trusted Role participants; (3) a cryptographic hash of the ceremony recording; (4) publicly verifiable cryptographic key attestation artifacts and verification instructions where supported by the HSM; and (5) direct written confirmation from the engaged Qualified Auditor (copying the CQRP) verifying the auditor's identity, the Section 2.6.1 assessment scope, and the scheduled review and reporting timeline.  
* Until the Qualified Auditor's written attestation is published, the operator MUST link that interim ceremony package from key\_generation\_attestation\_url in mtc-disclosures.json and Section 1.1 of the combined CP/CPS.  
* The operator MUST provide status updates on the audit and report to the CQRP at least every 30 calendar days, and MUST publish the Qualified Auditor's written attestation in its Repository within 7 calendar days of receipt and no later than July 1, 2027\. If the operator does not publish an attestation confirming Section 2.6.1 conformance by July 1, 2027, or the auditor identifies a material ceremony deficiency, it is a publicly reportable incident under Section 2.7.3 and the operator MUST immediately cease issuing new Subscriber certificates under affected keys.

### **Phase-in 7: dns-persist-01 validation (accountdigest)**

**Policy requirement:** Section 2.4.1 ("Domain Control Validation") incorporates Baseline Requirements Section 3.2.2.4.22 ("DNS TXT Record with Persistent Value"), which requires an accounturi parameter in the Persistent DCV TXT Record.

**Phase-in:** Before July 1, 2027, once a CA/Browser Forum Server Certificate Working Group ballot updating Baseline Requirements Section 3.2.2.4.22 to adopt draft-ietf-acme-dns-persist-04 (using accountdigest in place of accounturi) has passed its voting period, and before that update enters into force following the IPR review period, an MTC CA Operator MAY perform persistent DNS TXT validation in accordance with the passed ballot.

**Ends:** When the updated Baseline Requirements enter into force or on July 1, 2027, whichever comes first.

**Compensating controls:**

* The operator MUST conform to every normative requirement of the passed ballot, including multi-perspective corroboration, DNSSEC validation, and CAA checks.  
* Domain control validation data reuse MUST NOT exceed 10 days (per Section 2.4.1) or the record's persistUntil expiry, whichever is earlier.  
* If the ballot does not enter into force (for example, due to an IPR exclusion notice or withdrawal), the operator MUST immediately cease relying on accountdigest for new validations or new certificate issuance (including reuse of prior validations).  
* The operator MUST document its use of this method in its combined CP/CPS and disclose reliance on this phase-in in its public inclusion request.

## **Preparing for Phase 3**

Opening Phase 3 as quickly as possible is a top priority for the CQRP. We want to bring qualified operators into the CQRS without unnecessary delay, and we are actively working to accelerate the timeline to Phase 3 (currently targeted for 2027H2) as early deployment experience matures. At the same time, our primary commitment is to the security of Chrome's users, and meeting the immediate need for quantum-resistant certificates safely requires starting with the operators that already have a demonstrated track record running high-availability transparency infrastructure.

Organizations that do not meet the initial eligibility restrictions will be able to apply for inclusion as an MTC CA Operator beginning in Phase 3\. Every phase-in on this page ends on or before July 1, 2027 (aside from the wind-down, ending no later than December 31, 2027, for hardware-phased-in keys accepted before that date), after which Phase 2 operators must satisfy the CQRP Policy in full as well. If the CQRP begins accepting Phase 3 CA Cosigner inclusion requests for review before July 1, 2027, these phase-ins will close to new Phase 2 inclusion requests and new Phase-in 5 or Phase-in 6 key submissions on that date, as described above. Phase 3 applicants will be expected to meet the in-force version of the CQRP Policy in its entirety, without reliance on the phase-ins described on this page, so prospective operators are building toward the same long-term standard. Chrome will continue publishing CQRP Policy updates and Phase 3 criteria openly to give organizations clear visibility and time to plan, and starting technical, policy, and operational preparation now is the best way to be ready to apply as soon as Phase 3 opens.

In the meantime, these organizations are encouraged to:

- Participate in Chrome's [MTC Testing and Validation Trust Store](https://googlechrome.github.io/chromerootprogram/cqrp/testing/). Deploying a CA and Mirroring Cosigner in the test store allows prospective operators to test protocol conformance, certificate issuance, and operational tooling before Phase 3 opens. It also enables subscribers to better prepare for a transition to MTCs.  
- Begin aligning systems, hardware, and policies with the CQRP Policy. Because Phase 3 applicants will need to meet the policy in full without phase-ins, prospective operators can start now on requirements that carry long lead times: implementing ACME issuance, retrieval, and ACME Renewal Information (ARI) (Section 2.4.2, "Automation Support"); conforming issuance pipelines and pre-issuance linting to the Subscriber certificate and CRL profiles (Sections 2.4.3 and 2.4.4); drafting a dedicated combined CP/CPS with CA-specific implementation detail (Section 2.3.2, "MTC CA Operator Policies") and preparing public status and disclosure endpoints (Sections 2.1.1 and 2.2); and procuring validated HSMs with ML-DSA support and engaging a Qualified Auditor for key generation ceremonies (Section 2.6.1, "CA Cosigner Key Generation").  
- Prepare to operate a Mirroring Cosigner. As described in [Preparing and Applying for Inclusion](https://googlechrome.github.io/chromerootprogram/cqrp/apply/), prospective operators will be required to demonstrate reliable, high-availability, and consistent operation of their Mirroring Cosigner in the CQRS before their CA Cosigners will be considered for inclusion. Organizations that are prepared to apply as a Mirroring Operator as soon as Phase 3 begins will be able to start this period, and begin demonstrating their operational capability, at the earliest opportunity.  
- Plan to support [PQC Opt-out Certificates](https://datatracker.ietf.org/doc/draft-davidben-lamps-turducken-certs/) (for CA Owners currently included in the Chrome Root Store). Chrome encourages all Chrome Root Store CA Owners to support PQC Opt-out Certificates if and when the specification and any Chrome policy requirements are finalized, so Subscribers that need additional time to transition to MTCs retain a supported path during the broader post-quantum migration. CA Owners can begin now by planning whether and how they will issue X.509 certificates carrying embedded PQC Opt-out Certificates, preparing Subscriber guidance and operational documentation so they are ready to issue as soon as permitted, and exploring arrangements with CQRS-included MTC CA Operators to supply those embedded PQC Opt-out Certificates prior to joining the CQRS directly in Phase 3\.  
- Work with a CQRS-included operator to make MTCs available to their customers. As described in Section 2.4.3.2. ("Subscriber TLS Server Authentication Certificate Profile") of the CQRP Policy, Subscriber certificates MAY include a cosmetic name in the issuerAlternativeName extension for the commercial entity the Subscriber engaged. The CQRS-included operator remains the issuing MTC CA, responsible for domain control validation and adherence to the CQRP Policy. Once eligible to issue MTCs directly, these CA Owners can transition back to their independently operated services. The CQRP encourages CQRS-included operators to support these arrangements.
