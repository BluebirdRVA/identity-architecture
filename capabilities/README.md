# Identity architecture domains and capabilities

BluebirdRVA uses this catalog to classify identity architecture patterns by the decision an architect or implementer needs to make. Each capability has a name and a design question to help readers find the right entry.

[Core](#core) · [Privileged](#privileged) · [Extended](#extended) · [Integrations](#integrations) · [API](#api) · [Foundation](#foundation)

## How to classify a pattern

Choose the capability that best describes the pattern’s central decision. Record its full path as the **primary capability**. Add **related capabilities** when the design depends on another decision or control. Record identity populations and protocols separately so the same capability can be found across workforce, customer, partner and workload scenarios.

For example, a pattern about disabling a departed worker’s SaaS account belongs under **Core → Administration → Provisioning** if its acceptance test verifies the change at the target application. **Core → Administration → Identity Lifecycle Management** describes the departure event that triggers it. SCIM identifies the protocol used to carry out the change.

The first four layers group capabilities by functional domain. API and Foundation list capabilities directly. Two labels appear in more than one domain. For **Just-In-Time Access (JIT)**, choose Authentication when the decision concerns verifying the requester and Authorization when it concerns granting temporary rights. For **API Security and Management**, choose Authentication for caller verification and Authorization for permitted operations. The full path preserves that distinction.

## Model attribution

BluebirdRVA’s capability model draws on KuppingerCole Analysts’ Identity Fabric and IAM Reference Architecture. The names and placements below follow the BluebirdRVA model. The design questions are BluebirdRVA editorial guidance. KuppingerCole provides its own capability descriptions in the interactive architecture. [Explore the reference architecture](https://www.kuppingercole.com/identity-fabric-reference-architecture#iam-reference-architecture) · [Read the Identity Repositories entry](https://www.kuppingercole.com/identity-fabric-reference-architecture?topic=identity-repositories)


## Core

### Administration

| Capability | Design question |
| --- | --- |
| Identity Repositories | Where should identities, attributes and relationships be stored and retrieved? |
| Identity Information Quality Management | How are conflicting, stale or incomplete identity records detected and corrected? |
| Identity Proofing | What evidence establishes that an applicant is the person they claim to be? |
| Identity Lifecycle Management | Which events create, change, suspend or retire an identity? |
| Context Data Source Management | Which sources supply context for access decisions, and how is freshness established? |
| Provisioning | How is a required account or entitlement change applied and verified in a target system? |
| Decentralized Identity Administration | How are decentralized identifiers and their associated records created, updated or retired? |
| Entitlement Management | How are entitlements defined, owned and made available for assignment? |
| Workflow Management | How do approvals, handoffs and retries move an identity request to completion? |
| Self-Service | Which identity tasks can people complete themselves, and how is their authority verified? |

### Analytics and Risk

| Capability | Design question |
| --- | --- |
| Access Governance | Who should retain access, who reviews it, and how are review decisions carried out? |
| Application Risk Management | Which application characteristics justify stronger access controls or more frequent review? |
| Access Analytics | What do access grants and usage reveal about excessive or unusual access? |
| Identity Threat Detection and Response | Which identity signals indicate compromise, and who can contain the affected access? |

### Authentication

| Capability | Design question |
| --- | --- |
| Centralized Identity Authentication | Which shared authentication service verifies the claimant for participating applications? |
| Identity Federation | How does a relying party establish trust in another provider’s authentication result? |
| Decentralized Identity Authentication | How does a verifier authenticate a claimant using identifiers or credentials they control? |
| Strong Authentication & Passwordless | Which authenticators meet the required strength and support passwordless sign-in? |
| Adaptive Authentication | When should risk or context trigger a stronger authentication challenge? |
| Continuous Authentication | Which evidence should trigger reverification of a user during a session? |
| Just-In-Time Access (JIT) | When must a claimant authenticate or step up as part of a just-in-time access request? |
| SSO | How can a user sign in once and reach multiple participating applications? |
| Credentials Management | How are credentials issued, bound, recovered, replaced and revoked? |

### Authorization

| Capability | Design question |
| --- | --- |
| Static Access Control | Which preassigned roles or access rules determine whether a request is allowed? |
| ABAC - PBAC - xBAC | Which attributes and policies determine whether an action is permitted in this context? |
| Federated Authorization | How does a service evaluate authority conveyed across a trust boundary? |
| Just-In-Time Access (JIT) | What triggers a temporary access grant, and how does it expire? |
| Web Access Management | Where are access requirements enforced for web applications and protected routes? |
| Continuous Authorization | When should a service revisit an existing access decision as conditions change? |


## Privileged

### Administration

| Capability | Design question |
| --- | --- |
| Secrets Management | How are application secrets stored, retrieved, rotated and retired? |
| Privileged Credentials Management | How are credentials with administrative power issued, protected and rotated? |

### Analytics and Risk

| Capability | Design question |
| --- | --- |
| Privileged Session Management | How is an administrative session brokered, supervised or terminated? |
| Privileged User Behavior Analytics | Which departures from an administrator’s usual behavior warrant investigation? |

### Authentication

| Capability | Design question |
| --- | --- |
| Shared Account Password Mgmt | How can an authorized operator use a shared account while preserving individual accountability? |
| Session Recording and Analytics | What privileged activity should be captured, and how can reviewers reconstruct the session? |

### Authorization

| Capability | Design question |
| --- | --- |
| Privileged Just-In-Time Access | How is administrative access activated for a bounded task and removed afterward? |
| Privilege Elevation | How may a principal gain the additional privileges needed for a specific operation? |


## Extended

### Administration

| Capability | Design question |
| --- | --- |
| PKI | How are certificates issued, validated, renewed and revoked under a trust policy? |

### Analytics and Risk

| Capability | Design question |
| --- | --- |
| Fraud Reduction and Intelligence | Which fraud indicators should affect an identity journey or trigger investigation? |
| Data Access Governance | Who can access sensitive data, and how are those permissions reviewed? |

### Authentication

| Capability | Design question |
| --- | --- |
| Cloud Access Security Broker | How can cloud application access incorporate identity and session controls? |
| Web Application Firewalls | How does a web application firewall complement an application’s identity controls? |
| API Security and Management | How does an API verify the calling client or its credential? |

### Authorization

| Capability | Design question |
| --- | --- |
| API Security and Management | How does an API decide which resources and operations a caller may access? |


## Integrations

### Administration

| Capability | Design question |
| --- | --- |
| Privacy and Data Protection | How are privacy choices and data-handling obligations applied in identity workflows? |
| License Management | How are licenses allocated or reclaimed when accounts and entitlements change? |
| IT Service Management | How do service requests, approvals and incidents connect to identity operations? |
| Contract Management | How do contract terms and end dates govern third-party access? |
| Mobile Device Management | How are device enrollment, ownership and management state made available to IAM? |

### Analytics and Risk

| Capability | Design question |
| --- | --- |
| Identity Data Governance | Who owns identity data, and how are its use, quality and retention governed? |
| XDR | How are identity signals correlated with detections across endpoints and other systems? |
| SIEM and SOAR | Which identity events reach monitoring teams, and which responses can be orchestrated? |
| IT Risk Mgmt / IT GRC | How are identity risks, exceptions and control evidence tracked by risk owners? |

### Authentication

| Capability | Design question |
| --- | --- |
| Secure service edge (SSE) | How should identity and device context inform security controls at the service edge? |
| CNAPP | How do cloud-native application protection findings inform workload trust decisions? |
| ZTNA | What identity and device checks precede access to a specific private resource? |

### Authorization

| Capability | Design question |
| --- | --- |
| Secure Information Sharing | How are recipients and permitted uses evaluated when protected information is shared? |


## API

| Capability | Design question |
| --- | --- |
| Identity API Layer | Which identity services should expose stable APIs, and what contracts do consumers rely on? |


## Foundation

| Capability | Design question |
| --- | --- |
| Data Model | How are identifiers, attributes, relationships and their meanings represented consistently? |
| Application Onboarding | What identity integration information and acceptance checks bring an application into service? |
| Identity Orchestration | How are identity services coordinated across a multistep user or system journey? |
| Performance Management | Which latency, throughput and capacity targets do identity services need to meet? |
| Health Management | How are failing identity dependencies detected, isolated and restored? |

[Architecture patterns](../patterns/) · [Program guides](../program/) · [Standards and guidance](../sources/) · [Repository catalog](../README.md)
