---
layout: page
title: Member Portal
subtitle: Secure Member-Facing Application and Protected Data Architecture
status: Work in progress
toc: true
permalink: /projects/mockco/member-portal/
---

I designed the Member Portal for MockCo, a simulated health insurer. The portal checks who can access a document and when they must authenticate again.

The [captured response](#protected-envelope-response-proof) contained ciphertext and no `plaintext` field. The browser reported success. I did not independently verify end-to-end decryption.

{% include page-toc.html %}


## Architecture

{% include evidence-figure.html
   src="/assets/images/member-portal/member-portal-diagram.png"
   link="/assets/images/member-portal/member-portal-diagram.png"
   alt="Member Portal architecture showing the member workstation, exact-route DMZ relay, Production backend, and Production PostgreSQL."
   caption="The browser requests a protected document through an exact-route DMZ relay. The backend checks access and returns an encrypted bundle."
%}

The runtime separates four responsibilities:

| Component | Responsibility |
|---|---|
| Member browser | Requests an encrypted bundle and reports the result of the local decryption attempt. |
| DMZ relay | Serves the frontend and forwards only explicitly implemented Member Portal routes. |
| Production backend | Enforces session, member-scope, step-up, CSRF, idempotency, and workflow rules. |
| Production PostgreSQL | Stores synthetic operational state, public references, sessions, grants, devices, preferences, and audit projections. |

The browser uses the same-origin entry point on `127.0.0.1:8080`. The relay forwards approved requests to the backend on `127.0.0.1:8084`.

The current runtime does not include a live Crown-Jewel storage or key-management service.

## Implemented UI

{% include evidence-figure.html
   src="/assets/images/member-portal/member-portal-ui-overview.png"
   link="/assets/images/member-portal/member-portal-ui-overview.png"
   alt="MockCo Member Portal showing an authenticated synthetic member session, document navigation, the protected-content boundary, and a selected document."
   caption="The implemented lab UI presents the authenticated member workspace, document navigation, protected-content boundary, and selected synthetic document. The persistent sign-in panel reflects the current implementation rather than a production authentication experience."
%}

The interface gives the browser a same-origin view of approved member workflows. It does not expose direct access to the Production backend, PostgreSQL, or unrestricted document plaintext.
## What I Designed

### Exact-route DMZ relay

The DMZ service is not a generic reverse proxy.

Each browser-facing route must be explicitly implemented and mapped to an approved backend route. Unsupported methods and paths are rejected rather than forwarded implicitly.

This keeps the relay's authority narrow and makes the exposed Production surface reviewable.

### Member-scoped authorization

The backend authorizes requests using the authenticated account, member relationship, and any active delegated-access grant.

Possession of a public member, document, session, device, or grant reference is not sufficient authority.

Where resource existence should not be disclosed, invalid cross-member targets can return a sanitized `404` rather than confirming that the target exists.

### Step-up and mutation controls

Sensitive operations use explicit preconditions:

- recent synthetic step-up;
- CSRF validation;
- request idempotency;
- member and account scope;
- operation-specific authorization.

Implemented mutations include communication preferences, access-grant creation and revocation, trusted-device revocation, and session revocation.

Idempotent replay returns the original completed result rather than duplicating the state change.

### Protected-document handling

The backend returns an encrypted document and public metadata. The relay forwards the bundle. For synthetic documents, the browser code derives a lab key with PBKDF2 and calls Web Crypto for AES-GCM decryption. The design keeps plaintext in component state, clears it on exit or failure and reports a sanitized outcome.

### Account-security workflows

The portal exposes member-facing security operations for:

- active sessions;
- trusted devices;
- delegated access grants;
- recent security activity;
- communication preferences;
- session and device revocation.

These views are projections over Production state rather than direct database or infrastructure access.

## Current Implementation

The table describes the synthetic document lab shown in the captures below. Validation entries refer to recorded lab checks.

| Capability | State |
|---|---|
| React/Vite member portal | Implemented |
| Same-origin DMZ frontend and relay path | Implemented and validated |
| Explicit relay route allowlist | Implemented and validated |
| Production FastAPI backend | Implemented |
| PostgreSQL-backed operational state | Implemented and validated |
| Synthetic cookie-backed sessions | Implemented |
| Synthetic recent step-up | Implemented |
| CSRF and idempotent mutations | Implemented and validated |
| Member-scoped and delegated access | Implemented and validated |
| Session, device, and grant revocation | Implemented and validated |
| Security activity and overview projections | Implemented |
| Protected-document envelope retrieval | Implemented for synthetic fixtures |
| Browser Web Crypto | Client implementation present. Outcome reported by the browser. |
| Production identity provider and MFA | Not implemented |
| Production key custody and recovery | Not implemented |
| Live Crown-Jewel storage | Unverified in this exercise |
| Complete zone-aware container packaging | Not implemented |

Separate work added a client for wrapped profile and claim bundles and a workflow for authorized downloads. Neither establishes live key custody or recovery.

## Evidence

### Security-control validation

{% include runtime-evidence-figure.html
   label="Selected security-control evidence"
   src="/assets/images/member-portal/member-portal-selected-security-control-evidence.png"
   alt="Terminal output showing selected Member Portal security-control validation results."
   caption="Relay-path validation denies protected-document access before recent step-up and allows it afterward. The same run validates decrypt-event reporting, delegated access, idempotent mutation replay, sanitized method rejection, and completion of the security-control harness."
%}

The validation run demonstrates:

- `403` enforcement before recent step-up;
- successful protected-bundle retrieval after step-up;
- successful sanitized decrypt-event reporting;
- idempotent preference, grant, device, and session mutations;
- authorized delegated profile access;
- sanitized rejection of an unsupported method;
- successful relay-path completion.

The test uses synthetic identities, records, credentials, and protected-document fixtures.

### Protected-envelope response proof

The capture shows selected response fields after login and step-up authentication.

{% include runtime-evidence-figure.html
   label="Protected-envelope response"
   src="/assets/images/member-portal/member-portal-protected-envelope-evidence.png"
   alt="Terminal output showing a successful protected-document bundle request and a sanitized encrypted-envelope response without plaintext."
   caption="The synthetic bundle has a nonzero ciphertext length, encryption metadata and no plaintext field."
%}

The [collection script](https://github.com/jk-security/jk-security.github.io/blob/main/evidence/member-portal/jks-022/collect-protected-envelope-evidence.sh) requires the private lab. It checks the response fields without printing credentials or ciphertext.

{% include runtime-evidence-figure.html
   label="Evidence collection script"
   src="/assets/images/member-portal/member-portal-protected-envelope-script.png"
   alt="Visual Studio Code capture showing the Bash script used to collect and sanitize the Member Portal protected-envelope response."
   caption="The script authenticates through the DMZ relay, performs synthetic recent step-up, requests the protected bundle, and prints only the fields required to demonstrate the encrypted-envelope contract."
%}

The response declared `plaintext_available: false`. The script also checked for a top-level `plaintext` field and found none.

### Runtime boundary validation

{% include runtime-evidence-figure.html
   label="Observed runtime boundary"
   src="/assets/images/member-portal/member-portal-runtime-boundary-evidence.png"
   alt="Terminal output showing Member Portal listeners, PostgreSQL runtime state, and relevant Docker networks."
   caption="The DMZ relay and Production backend are bound only to VM loopback on ports 8080 and 8084. PostgreSQL runs in Docker and is published only on loopback at port 5432. Production and Crown-Jewel networks exist as architecture scaffolding, while the application services currently run as host processes."
%}

The current local runtime uses:

- a host-process relay on `127.0.0.1:8080`;
- a host-process backend on `127.0.0.1:8084`;
- PostgreSQL in Docker on `127.0.0.1:5432`.

The screenshot proves local listener and storage exposure. It does not claim that the relay and backend are already packaged into their intended Docker trust zones.

### Protected-document flow

{% include evidence-figure.html
   src="/assets/images/member-portal/member-portal-protected-document-flow.png"
   link="/assets/images/member-portal/member-portal-protected-document-flow.png"
   alt="Sequence diagram showing Member Portal authorization, recent step-up enforcement, protected-document delivery, browser decryption, and sanitized audit reporting."
   caption="The design requires a valid session, recent step-up and member authorization before the browser receives a bundle. The browser reports the outcome through the relay."
%}

The decrypt outcome is client-reported. The backend records the sanitized event but does not independently prove that browser decryption succeeded.

## Key Decisions

### Keep routine plaintext at the authorized endpoint

I designed the portal so that the authorized browser handles routine decryption. The captured response supports the delivery part of that design. Production key custody, recovery and exceptional access remain open.

### The DMZ relays explicit routes; it does not expose a generic proxy

A generic forwarding endpoint would expand the backend surface whenever Production added a route.

Requiring an explicit relay mapping keeps public exposure deliberate and reviewable.

### Public references are not authorization tokens

Stable public references improve API usability, but possession of a reference must not grant access.

Every protected operation still evaluates the session, account-to-member relationship, active grants, and required step-up state.

### Sensitive mutations are idempotent

Network retries are normal in distributed systems.

Mutation request references allow replay to converge on the original result without creating duplicate grants, revocations, audit records, or preference changes.

### Limit plaintext in the browser

The design keeps plaintext in component state and excludes it from persistent browser storage, URLs and service logs.

### Errors reveal only necessary information

Authentication, authorization, step-up, unsupported-method, and upstream failures return stable sanitized responses.

Internal database identifiers, stack traces, infrastructure names, and unrestricted backend errors are not part of the browser contract.

## Failure Modes and Controls

| Failure mode | Current behavior |
|---|---|
| Missing or invalid session | Request fails with a sanitized authentication response. |
| Valid session without recent step-up | Sensitive document operation fails with `recent_step_up_required`. |
| Cross-member or unavailable resource | Request fails without exposing unrestricted resource details. |
| Repeated mutation request | Original completed result is returned with replay status. |
| Unsupported relay route or method | Request is rejected rather than forwarded generically. |
| Backend unavailable | Relay returns a sanitized upstream failure. |
| Browser decrypt failure | Plaintext state is cleared and a bounded outcome may be reported. |
| PostgreSQL unavailable | Persistence-dependent operations fail rather than silently falling back to in-memory authority. |

## Boundaries and Tradeoffs

The current implementation is intentionally bounded:

- identity and step-up are synthetic;
- protected-document fixtures use lab credentials and lab-derived keys;
- the capture covers a synthetic document and a client-reported outcome;
- the exercise does not establish live Crown-Jewel storage or key custody;
- the relay and backend currently run as host processes;
- PostgreSQL is loopback-published for local development;
- the project does not demonstrate production recovery, hardware-backed key custody, availability, scale, or operational SLOs.

These constraints keep the system inspectable while the authorization, mutation, encrypted-envelope, and failure contracts are validated.

## Intended Evolution

### Production identity and recovery

The next identity phase requires a real identity provider, MFA or equivalent step-up, account recovery, device enrollment, and revocation semantics.

Recovery must restore legitimate access without creating an unrestricted enterprise decrypt capability.

### Crown-Jewel protected storage

The longer-term architecture places encrypted protected content and key metadata behind a separate Crown-Jewel service boundary.

That work requires explicit decisions for:

- key enrollment and custody;
- wrapping and re-wrapping;
- device loss and recovery;
- key rotation and revocation;
- service-to-service authorization;
- audit and emergency-access controls.

### Zone-aware runtime packaging

The relay, backend, and storage dependencies should be packaged into the intended network topology.

The target runtime should expose only the browser entry point while keeping backend and database services inside their assigned trust zones.

---

## Next Milestone
{: .toc-ignore }

The next milestone is to package the Member Portal runtime into explicit DMZ and Production networks while preserving the currently validated same-origin and exact-route behavior.

That work should:

1. containerize the relay and backend;
2. remove unnecessary backend and database host publication;
3. add network-boundary validation;
4. preserve the existing security-control smoke suite;
5. keep Crown-Jewel integration explicitly out of scope until key-management requirements are approved.

## My Contribution

I defined the trust boundaries, access rules and acceptance criteria. I reviewed the response fields and relevant source with AI assistance. Coding agents implemented most of the portal and its automated checks.

## Relationship to MockCo
{: .toc-ignore }

Member Portal is one of the two primary application workstreams in the MockCo architecture lab.

The [Security Operations Platform](/projects/mockco/security-operations-platform/) explores how Production establishes trusted operational state from externally influenced vulnerability and inventory data.

Member Portal explores external identity, member-scoped authority, encrypted content delivery, delegated access, and browser plaintext boundaries.

Both applications are developed through the [Agent Harness](/projects/agentic-development/agent-harness/), with architecture, security decisions, validation expectations, review, and final acceptance remaining Human Lead responsibilities.