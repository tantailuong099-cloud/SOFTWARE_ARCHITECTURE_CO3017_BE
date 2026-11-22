# TMC Attendance & Access Control System

*An architecture and design study guide, based on the Milestone 2 report and the source snapshot from 22 November 2026*

This guide follows one employee's journey through a factory gate. It starts with the business problem, follows the scan through the actual implementation, explains the principles behind the design, and then asks whether we would make the same decisions under different conditions. Read it in order the first time. Later, the headings are meant to help you revisit a topic without having to reread everything.

Reading path: [the problem and architecture](#1-understand-the-system-before-judging-its-architecture), [the implementation](#2-follow-a-scan-through-the-implementation), [SOLID and patterns](#3-understand-the-solid-principles-and-design-patterns-through-our-code), then [evaluating alternatives](#4-evaluate-the-design-and-learn-to-defend-a-decision).

The source snapshot is frontend commit `45ad820` and backend commit `60b8d1d`. The report describes the team's intended architecture; the source shows what was implemented at those revisions. Where they differ, the distinction is made explicit. The repository's verification document reports test results, but those tests were not independently rerun to produce this guide.

## 1. Understand the system before judging its architecture

### 1.1 Start with the factory gate, not the framework

Imagine an employee arriving for a morning shift at TMC's Bình Dương factory. They display a QR code, a gate station scans it, and the turnstile should unlock if the employee is allowed in. At the same time, the company needs a dependable record of what happened. The employee may need that record later to resolve an attendance dispute, and HR/Payroll needs raw records for its monthly processing, with the report requiring delivery before noon on the first calendar day of each month.

A simple demonstration could read a QR string, display "Access granted," and move on. That would miss several questions that matter in a real gate system. Was the code issued by TMC? Has it expired or been used already? Is the employee still active? Does the employee belong to the factory served by this station? Did the database record the decision? Did the turnstile actually acknowledge the unlock? If the network drops halfway through, will a retry create another record or another unlock?

The system therefore has two related responsibilities that must be kept distinct. **Access control** decides whether a particular attempt should be allowed. **Attendance recording** preserves evidence about that attempt. A valid credential alone is not permission to enter a particular gate, and an approved access decision alone does not prove that the physical turnstile moved.

The project covers two factories, Bình Dương with roughly 800 employees and Long An with roughly 600. Its main actors include employees, security guards, supervisors, HR staff, and administrators. The external turnstile controller and HR/Payroll system sit outside TMC's application boundary. The project is not supposed to calculate payroll itself or develop the third-party controller hardware. Those scope boundaries explain why the software must integrate with outside systems without assuming it owns them.

The eight use cases in the report can be understood as a connected set rather than eight independent features. Employees obtain and display QR credentials. Administrators manage the credentials and gate stations. A gate station handles check-in or check-out. Authorized users examine recent or historical events. HR exports the records it needs. Administrators manage access and inspect operational status. The scan at the gate is the center of the design because it connects identity, station configuration, access decisions, durable records, and physical hardware.

### 1.2 Requirements become architectural priorities

Functional requirements tell us *what the system must do*. Architecture quality attributes tell us *how well it must behave*, especially under stress or failure. The report prioritizes four: data integrity, reliability, performance, and security. It also identifies interoperability, maintainability, auditability, and recoverability as supporting attributes.

These priorities are not independent. They can pull the design in different directions.

Data integrity means an attendance event should not be duplicated, silently lost after a successful commit, or contradicted by another event claiming the same request identity. Reliability means predictable handling of failures: a timeout should not turn into an uncontrolled second unlock. Security means that a forged or copied credential should not be accepted just because its text looks familiar. Performance means the kiosk needs to respond promptly during a shift change rather than making employees wait at the gate.

The report sets a **2.0-second target** for a kiosk unlock signal or final denial under an estimated peak workload of about **800 transactions in 30 minutes per factory**. This is a requirement, not an achieved benchmark. It is also different from a promise that the physical turnstile completes its motion within two seconds. The requirement drives a short synchronous path for gate decisions and discourages slow reporting or export operations from blocking scans. A separate operational-query target is five seconds for standard authorized searches over the current three-month window.

Consider a choice that improves speed by storing recent requests only in memory. It might reduce database work, but it would weaken retry safety when the server restarts. Or consider sending an unlock before saving the decision. The gate might respond sooner, but a database failure could leave physical access without the expected durable record. These examples show why an architecture decision should be evaluated against several quality attributes, not just its simplest success path.

The report's style-selection exercise gives the four primary characteristics 70% of the decision weight, divided evenly at 17.5% each. The four supporting characteristics share the remaining 30%, or 7.5% each. This weighting tells us what the team valued. It is an argument based on the assignment's requirements, not an objective ranking of all possible software architectures. The resulting scores were 4.20 for Layered Monolith, 4.68 for Modular Monolith, 4.23 for Service-Based Architecture, and 3.80 for Microservices. The report also applied a minimum score of four to each primary characteristic. Those scores help explain the decision, but they are not load-test results.

### 1.3 Why a Modular Monolith?

A monolith is an application deployed as one main unit. That says little, by itself, about the quality of its internal organization. A monolith can contain carefully separated modules, or it can become a tangled collection of classes that call one another freely.

In a **Layered Monolith**, the most visible organizing rule is often technical: presentation, business logic, and persistence. This is familiar and practical for small applications, but it can make business ownership less clear as features grow. A change involving QR credentials might spread across large shared service and data layers.

In a **Modular Monolith**, the application is still deployed together, but code is organized around responsibilities and module boundaries. Identity and credential management, gate management, access processing, reporting, and integrations have distinct reasons to change. Modules can communicate inside the process, so the system avoids introducing network failure between every step of a gate transaction. The architecture is modular because responsibilities are separated, not because NestJS has a `@Module` decorator.

A **Service-Based Architecture** divides some of those responsibilities into separately operated services, usually coarser than the many independently deployed units of Microservices. That can help with independent scaling or team ownership, but it means integration over the network for at least some workflows.

With **Microservices**, independently deployed services have clearer operational independence and can own their own data. That becomes attractive when there are genuine differences in scale, release schedules, or team ownership. But consider a scan that must validate a QR presentation, check the employee, check the station, create a durable event, and authorize a controller call. If those responsibilities live in several services with separate databases, a local PostgreSQL transaction can no longer commit all their changes together. The team now needs to reason about messages, retries, eventual consistency, distributed tracing, and partial failure.

Microservices do not make such a system impossible. They make the coordination problem more explicit and more expensive to solve. For two factories, a relatively focused workload, and a small development team, the report chose not to pay that cost yet. A Modular Monolith provides a practical middle ground: one deployable backend with explicit responsibility boundaries.

The choice has disadvantages. A fault in the single application can affect multiple modules, and the modules may compete for the same process and database resources. Deployment and scaling are largely shared. Perhaps most importantly, the boundaries can erode: if every feature reaches into every other feature's database models, the application gradually becomes modular only in its folder names. Good module design requires discipline, ownership rules, and tests that exercise the intended boundaries.

So the argument is not "Monolith is always better than Microservices." It is "For these requirements, keeping transaction-sensitive operations local is more valuable than independent service deployment." If the organization later has many factories, separate service teams, and very different scaling needs, the comparison should be performed again.

### 1.4 Logical modules, implemented modules, and deployment are different views

A frequent source of confusion is that the report describes **nine logical architectural modules**, while the backend contains **six implemented NestJS modules**. Both descriptions can be correct because they answer different questions.

The report's nine logical responsibilities are Identity & Credential Management, Gate Management, Access Control, Reporting & Export, Turnstile Adapter, HR/Payroll Adapter, Security & Authorization, Audit & Traceability, and System Operations. This is a design view: it identifies responsibilities and the boundaries we want to preserve.

The implementation has `AuthModule`, `UsersModule`, `UserQRModule`, `GateStationModule`, `AttendanceEventModule`, and `TurnstileModule`. Several logical responsibilities share one implemented module. For example, the attendance module contains services for live scans, queries, offline reconciliation, signed import, and HR export. Security is partly implemented using authentication guards and shared providers rather than an independent `SecurityModule`. Audit information is carried in persisted events and related records rather than being an entirely separate deployable component.

A **logical view** explains who owns decisions and data. A **component-and-connector or runtime view** explains which objects and services communicate to handle a request. An **allocation or deployment view** explains where the software runs. These views complement one another. Showing six NestJS modules does not answer where the kiosk is hosted; showing a deployment diagram does not establish who owns QR validation.

At a high level, the implemented path is:

```text
Employee QR display                 Gate kiosk (Flutter)
          |                                |
          | QR presentation                | scan request
          +------------------------------->|
                                           v
                                   NestJS REST backend
                                           |
                      +--------------------+------------------+
                      |                    |                  |
                 UserQR/Gate         AccessScanService    Auth/roles
                      |                    |
                      +--------------------+
                                           |
                                   PostgreSQL records
                                           |
                                 ITurnstilePort adapter
                                           |
                                  Simulator in prototype

                  HR export: records -> simulated response
```

The Flutter application is also structured by feature. Screens and widgets handle presentation, Riverpod controllers manage state and user interactions, repositories perform network access, and domain-facing interfaces such as `DynamicQRSource` give controllers focused contracts. The UI does not have its own copy of authoritative access rules. It asks the backend to decide.

The presentation describes Flutter as an Android application, with a backend hosted on Render and a separate PostgreSQL deployment. The source is cross-platform Flutter, and the later integration evidence specifically reports a successful Windows build. The report leaves detailed production placement and high-availability topology open under ADR-006. These are different levels of evidence: a deployment drawing represents an intended or demonstrated arrangement, but a source archive alone does not verify an operational mobile release, a failover topology, or a live installation at either factory.

The technology choices support this structure. Flutter provides one UI codebase and reactive state management. NestJS supplies HTTP controllers, module composition, dependency injection, and guards. Sequelize maps application objects to PostgreSQL tables. PostgreSQL supplies transactions, row locks, and uniqueness constraints, which are especially relevant to retries and single-use QR presentations. Those guarantees matter more to the architectural argument than the brand names of the frameworks.

### 1.5 The decisions worth remembering as a connected argument

The report records eight architecture decision records, or ADRs. An ADR explains a decision, its context, and its consequences so future developers can understand why the design looks the way it does. They are not eight unrelated rules:

| ADR | Decision, in plain language | What it protects |
| --- | --- | --- |
| ADR-001 | Use a Modular Monolith with explicit boundaries | Maintainability and manageable coordination |
| ADR-002 | Validate QR credentials against current user and gate authorization | Access security and correctness |
| ADR-003 | Correlate requests; commit decisions before controller dispatch | Data integrity and controlled retries |
| ADR-004 | Design HR export around stable batches and durable retry state | Reliable external delivery (target design) |
| ADR-005 | Share security, privacy, and audit rules | Consistent enforcement |
| ADR-006 | Keep one core application boundary; defer detailed physical topology | Avoid premature infrastructure commitments |
| ADR-007 | Define dynamic QR credential and replay rules | Reduce forgery and reuse |
| ADR-008 | Separate offline evidence from live gate decisions | Recovery without untrusted re-actuation |

ADR-004 is particularly important to read carefully: the **target design** includes a durable export outbox and stable batch identity, but the current `HrExportService` returns a simulated receipt. An ADR records architectural intent; it does not prove that every part of the decision is already implemented.

With the overall structure in place, we can now follow the gate request and see why the code contains the mechanisms described by these decisions.

## 2. Follow a scan through the implementation

### 2.1 A QR code is a claim, not an access decision

An employee's QR code is presented to the kiosk, but the kiosk should not make an authoritative decision merely by recognizing the text. The backend must first decide whether the credential is authentic and still valid, and then whether its owner is allowed through the selected gate.

The distinction is easiest to understand through a concrete example. An active employee from Bình Dương could hold a correctly signed, unexpired QR presentation. If that employee scans at a Long An gate, the credential may be valid while the access attempt is denied. Likewise, an employee whose account becomes inactive should not enter simply because a presentation was issued a few seconds earlier. **Credential validity establishes a claim about identity; access authorization evaluates that identity in the current context.**

The Flutter `GateStationNotifier` constructs a scan request with a `requestId`, station identifier, QR payload, and device timestamp, then asks `GateStationRepository` to submit it through Dio. A successful network call returns a server decision and controller outcome. The client uses those fields to decide what the kiosk should display. A server-approved access decision with a controller failure or unknown outcome is presented differently from a confirmed unlock.

In the backend, `AttendanceEventController` receives `POST /api/access/scan` and delegates to `AccessScanService`. The service is responsible for the sequence of decisions, not for rendering the kiosk or implementing a particular controller protocol. It asks `GateStationService` whether the station is active, uses the narrow `ScanCredentialValidator` contract to inspect the QR credential, checks the employee's active status and factory assignment, and stores the outcome.

The current scan route has a security limitation: it does **not** require a backend JWT or a separately authenticated station identity. The server still validates the station's configuration and the credential, but supplying an existing station ID is not equivalent to proving that a trusted physical kiosk sent the request. A production deployment would need a credible station authentication and authorization design, potentially using device-bound credentials or mutual TLS, with protection against key theft and replay. The frontend's UI restrictions do not replace that server-side boundary.

### 2.2 Why retries are harder than they look

Suppose an employee scans once. The backend successfully records the result, but the kiosk's connection drops before the response arrives. From the kiosk's point of view, the result is unknown. Retrying seems reasonable. Yet without safeguards the second HTTP request could produce a second attendance event or a second unlock attempt.

This is the problem **idempotency** addresses. For this workflow, idempotency means that processing the same logical request again should not repeat its committed effects. It does not mean that every new scan by the same employee must be rejected. Two genuine attempts need distinct identities; a retry of one attempt must preserve the original identity.

Our scan request has a stable `requestId`. The backend computes a SHA-256 fingerprint from the station ID, QR payload, and device timestamp. If it finds a previously committed request with that ID, it checks whether the fingerprint and station match. A matching retry can restore the recorded result. Reusing the same ID for different content produces a conflict instead of silently adopting the old result.

Why store both an ID and a fingerprint? The ID answers "Have I seen this logical request?" The fingerprint answers "Is the caller presenting the same request or trying to attach different content to that identity?" They solve different parts of the problem.

Why not hold processed IDs in a `Set` in server memory? A memory-only set disappears when the process restarts and is not automatically shared across multiple backend instances. Here, the request claim lives in PostgreSQL. Database uniqueness and transaction behavior make it possible for competing requests to converge on a single committed claim even if they arrive concurrently.

There is a subtle limitation to remember: idempotency depends on **reusing the original ID**. If the client invents a new ID after a network timeout, the backend cannot know that it was intended as the same operation. The current Flutter notifier creates a new ID when a user begins a new `submitScan` call; the stored request object retains its original ID when queued and retried through the offline reconciliation flow. Client behavior is part of the guarantee.

The backend also has different kinds of denial. If a station is unknown or inactive, the service returns a denial before its main access-event transaction. If a QR payload cannot be recognized as a company credential, it commits a request claim marked `REJECTED_NO_EVENT` but does not create an employee attendance event. If the credential is recognized but invalid, or the employee is not eligible for that factory gate, the service records a denied access event. The distinction reflects the report's privacy and audit goals: keep accountable events for recognized identities without turning arbitrary unknown QR strings into employee records.

### 2.3 The transaction is the consistency boundary

A database transaction groups changes so that they either commit together or roll back together. For an approved online scan, several changes are connected: claim the Request ID, validate and consume the one-time QR presentation, create an access event, and associate that event with the claim. If one of those operations fails before commit, we do not want the database to retain only half of the result.

The backend places those actions inside one PostgreSQL transaction. To claim the request, it uses an insert with `ON CONFLICT DO NOTHING`, then distinguishes a fresh claim from an existing one. The database-backed QR validator receives the same Sequelize transaction. It locks the presentation row before checking whether it was consumed and marks it consumed within the transaction. The service then creates the approved or denied event and updates the request claim.

The row lock matters when two scan requests present the same QR token at nearly the same time. Without coordinated access to the presentation row, both requests might see it as unused. With the appropriate lock and transaction, one can consume it, while the other sees that it is no longer eligible. A unique presentation ID and signed token are useful, but they are not enough on their own; the one-time rule must be enforced against shared persistent state.

The transaction also explains what happens during a database failure. If event insertion fails after the QR presentation has been marked consumed, PostgreSQL can roll back both modifications. The backend's PostgreSQL integration test checks this kind of rollback. A failed transaction should not burn a credential while leaving no corresponding committed decision.

This design uses PostgreSQL's specific facilities because they are useful for the correctness requirement. It also creates coupling: `AccessScanService` knows Sequelize models and its credential-validation port accepts a Sequelize transaction. The adapter boundary is therefore not perfectly independent of persistence technology. That is a conscious tension between architectural purity and the practical need for an atomic, transaction-aware operation.

There is another important detail: the QR presentation may be consumed during validation even if the later factory-gate authorization denies the request. The credential's one-time presentation has been used in an attempted access, and the event records the denial. That is consistent with a strict single-use presentation model, although it means the employee may need a fresh presentation before trying again at the correct gate.

### 2.4 Why the turnstile is outside the database transaction

After committing an approved access event, the system still needs to tell the physical turnstile to unlock. Why not send the command while the database transaction is open?

The problem is that a PostgreSQL rollback cannot reverse a mechanical action. If the controller receives an unlock command and the subsequent database write fails, the physical gate may already have opened. Holding locks while waiting for hardware also makes the database sensitive to controller latency and timeouts.

Our implementation therefore separates **the access decision** from **the controller outcome**. It first records the approved decision as `CONTROLLER_PENDING`. Once the transaction commits, the service atomically claims the right to dispatch that event by setting `dispatchClaimedAt` and changing the outcome to `CONTROLLER_UNKNOWN`. Only the request that successfully claims dispatch ownership calls `ITurnstilePort.unlockTurnstile(...)`.

If the adapter reports an acknowledged unlock, the event becomes `CONTROLLER_CONFIRMED`. If it reports a mechanical fault, the outcome becomes `CONTROLLER_FAILED`. If it times out or throws, the outcome remains `CONTROLLER_UNKNOWN`. A request that finds dispatch already claimed does not issue another unlock command.

```text
Transaction A (PostgreSQL)
  claim Request ID
  validate / consume QR presentation
  store approved or denied event
  link Request ID to event
  COMMIT
         |
         v
Separate conditional database update
  claim one controller dispatch attempt
  mark outcome UNKNOWN before calling hardware
         |
         v
External turnstile adapter
  confirmed -> persist CONFIRMED
  fault     -> persist FAILED
  timeout   -> retain UNKNOWN
```

This ordering is a careful trade-off. Consider three crash windows. If the process crashes before the first transaction commits, the database rolls back its partial work. If it crashes after the decision commit but before claiming dispatch, the event may remain pending; the current request path does not establish an automatic background recovery worker that safely completes it. If it crashes after claiming dispatch but before or during the hardware call, the outcome remains unknown and the system avoids blindly issuing the command again.

The last case is particularly instructive. It is possible for the event to say `CONTROLLER_UNKNOWN` even when the controller never received a command. This is not evidence of a perfect guarantee. It is evidence that the design prefers **not duplicating a potentially dangerous physical command** over automatically trying again whenever confirmation is missing.

We should be precise about the terminology. The code supports an **at-most-once application-level dispatch attempt** for an event, with a persistent claim. It does not prove exactly-once physical actuation, which would require additional guarantees from the external controller. A confirmed response is evidence that the simulator or controller reported success, not independently verified proof of someone passing through the gate.

The port uses an 800 ms timeout parameter for the controller attempt. That is a component-level bound, not a measured two-second end-to-end service guarantee. The complete kiosk response also depends on network latency, authorization, database time, and client processing.

### 2.5 Dynamic QR: why a signature alone is insufficient

A static QR code can be photographed and reused. A dynamic code changes regularly and becomes less useful to someone who copies it. But frequent rotation alone is insufficient: we also need to know who issued the code, when it expires, and whether it has already been used.

In database mode, `SequelizeQrCredentials` issues a JWT presentation with a unique `jti`, a default lifetime of 30 seconds, a reference to the underlying credential, and a signature created using `QR_JWT_SECRET`. It also persists a presentation record. The backend verifies the token and then checks the presentation and current credential/user state, using a row lock when consuming it. The token is a signed presentation, not a complete access decision.

Several security ideas work together. The signature protects against unauthorized modification by parties that lack the signing key. Expiration narrows the useful lifetime of a stolen token. The stored `jti` and consumed timestamp prevent another accepted use of the same presentation in database mode. Checking whether the credential was revoked or the user became inactive helps prevent an old issued token from bypassing current authorization. Finally, the scan service checks the factory and station context.

The frontend's `DynamicQRController` retrieves a presentation through a narrow `DynamicQRSource` interface. It checks the issuer-supplied expiration time, shows a countdown, and refreshes the presentation. It also tracks a request generation so an older HTTP response cannot overwrite a newer selection. This is a useful client-side design: the UI manages display and freshness, while the backend remains responsible for authentication and consumption.

The codebase still includes a separate legacy compatibility mode. Its dynamic format is an HMAC-based `TMC:DYN:...` payload with a roughly 60-second timestamp window and process-local nonce tracking. That is **not RFC 6238 TOTP**, and its in-memory replay set is not equivalent to the PostgreSQL single-use record. Database mode deliberately rejects legacy TMC payloads. The Flutter employee screen also retains a legacy static/demo option, which should not be confused with a credential that the current database mode will authorize.

Why keep both modes? Compatibility and demonstration history are understandable reasons in a course project. However, the modes have different trust guarantees, which makes them poor candidates for careless interchangeability. In a production system we would normally reduce or eliminate the legacy surface rather than treat all QR implementations as equally secure.

### 2.6 Offline operation: two protocols, two different meanings

Consider a gate station losing its network connection during a shift change. The easiest idea is to store scans locally and upload them later. But a raw QR string and a client timestamp do not prove that an employee was authorized when the event occurred. A disconnected kiosk cannot query the central database for current revocation or station configuration. The problem involves trust, not only storage.

The report proposes an **Edge Transaction Agent** with a bounded local policy cache, a durable store-and-forward journal, and later reconciliation. Such a component could continue making certain decisions within a signed or otherwise trusted policy window, record what it did locally, and synchronize evidence after the link recovers. It would need device key protection, cache expiry rules, durable writes, sequence integrity, and an agreed response to revoked employees or stale policies. This is the target architecture, not a completed Flutter feature.

The implemented system has two separate synchronization forms:

**Mode 1: Flutter raw-scan reconciliation.** `GateStationNotifier` can simulate being offline and store `SubmitScanRequest` objects in an in-memory queue. Each entry remembers its request ID, station, backend endpoint, QR payload, and device timestamp. On reconnection the client sends a small batch through the legacy-compatible sync request. The latest backend implementation, `LegacyOfflineSyncService`, performs **read-only reconciliation**. It checks whether the exact request ID and fingerprint already correspond to a committed live result. If so, it acknowledges the duplicate. If it has never seen the request, it returns `PENDING` with `SIGNED_EVIDENCE_REQUIRED` rather than generating a new approved event. Contradictory identities produce an error. The client removes only terminally acknowledged entries and keeps pending items.

This means the Flutter queue can help settle a case where the server committed a live request but the client missed the response. It **cannot independently backfill new unsigned offline attendance**. It is also not durable: a process termination can destroy the queue. The interface calls this an offline buffer, but it is not the fully autonomous and durable edge agent envisioned in the report.

**Mode 2: Signed historical import.** `OfflineSyncService` accepts a different batch format containing signed event evidence. The backend reads station trust configuration from `OFFLINE_SYNC_TRUST_JSON`, verifies Ed25519 batch and event signatures, checks the batch digest and event identities, verifies a trusted policy snapshot and validity window, and uses PostgreSQL uniqueness constraints to prevent duplicate batch/request/event insertion. A signed event carries the claimed access decision and controller outcome as historical evidence. Importing it **must not call the live turnstile again**. An acknowledgement can indicate acceptance, duplication, rejection, or conflict.

The signature proves that the evidence was produced by an entity holding the trusted private key, under the configured verification rules. It does not, by itself, prove that the physical event was true. Correctly provisioning and securing the signing device and its policy cache is essential. The current Flutter kiosk does not produce the Mode 2 evidence format, so the backend's signed-import capability does not amount to a complete deployed offline pipeline.

This distinction reflects a deliberate trust boundary. If the system accepted every unsigned backdated scan, anyone able to call that endpoint could invent attendance events. The backend's safer behavior sacrifices some offline availability. If the business requirement changed to "gates must continue admitting eligible employees for several hours without central connectivity," the edge-agent design would need to become a real, tested, durable component.

### 2.7 Authentication, authorization, and who can see the records

We have been talking about the employee presented at the gate. There is a different identity question when someone signs into the management application: **Who is operating the software, and what are they allowed to do?**

The backend uses JWT-based authentication, session persistence, and role checks. A JWT helps carry an authenticated identity between requests, but a signed JWT does not automatically mean that the session should remain active forever. The authentication code uses persistence abstractions for identity lookup and token sessions. The access guard checks whether a session is active, so logout or session revocation can matter after the token was issued. Refresh-token rotation is implemented with transactional coordination to reduce concurrent reuse.

Authorization is then applied at particular endpoints. Employees should be able to obtain their own QR presentations rather than someone else's. Admin and HR roles can read wider attendance datasets, while other users are scoped to their own employee identifiers. Recent station events are available only to authorized operational roles, and HR export is restricted to administrators or HR staff. Gate station administration has separate write permissions. This is **role-based access control**, or RBAC, combined with ownership checks where roles alone are too broad.

The frontend must handle another risk: the application can change its backend API endpoint. A token issued by backend A must not be attached to requests to backend B merely because the user typed a new URL. The current Flutter code stores tokens with their issuing endpoint, compares the canonical scheme, host, port, and base path, and only adds the bearer header when the request matches that endpoint. It also clears authentication state on endpoint changes. This is a concrete example of security requirements influencing client architecture, not just backend guards.

The boundary is still incomplete. Live `/api/access/scan` and the compatibility sync endpoint are callable without authenticated device sessions. In signed offline mode the Ed25519 evidence provides a different source of trust, but it does not turn the raw scan route into a device-authenticated API. A production design should explicitly define who or what a station is, how its credentials are provisioned, and what actions it may request for a specific factory and direction.

### 2.8 HR export is a different reliability problem

HR/Payroll does not need to receive turnstile commands. It needs accurate raw access events in a usable period and a dependable way to receive them. That makes it a good candidate for asynchronous processing, separate from the latency-sensitive kiosk path.

The target design in ADR-004 uses a stable batch ID and a **durable outbox**. An outbox is a database record that says, in effect, "This batch has been prepared and still needs delivery." A background worker can attempt delivery, record an acknowledgement, and retry after a network failure without losing which batch it was handling. If the receiving HR system supports deduplication by batch ID, retries need not create duplicate imports.

The actual `HrExportService` is more limited. It reads events for a requested month using a half-open UTC range (including the first instant of the month and excluding the first instant of the next). It generates a batch identifier, counts events, returns a sample of up to ten events, and reports `MOCK_ACKNOWLEDGED` with `SIMULATED` delivery. It does **not** transmit a production batch to HR/Payroll, retain a durable outbox record, or obtain a real external acknowledgement. Its current random batch identifier should not be mistaken for a stable, persisted retry identity.

Why discuss an outbox if it has not been built? Because the design requirement explains why a direct "query database and fire one HTTP request" implementation is not sufficient for reliable monthly delivery. If the HR API is unavailable, the system needs a way to remember pending work. If the network drops after HR accepts a batch but before our backend receives its response, both systems need a shared identity to reconcile the ambiguity. The outbox addresses durable retry state; the receiving system's idempotency addresses duplicate imports. Both sides are needed for a strong integration guarantee.

### 2.9 What the tests establish, and what they do not

The newer repository evidence document reports 67 passing backend unit tests across ten suites and 16 passing HTTP end-to-end tests across two suites. The PostgreSQL tests cover situations such as repeated and concurrent requests, consumption and rollback behavior, authentication, offline import, and process recreation. The tests use a substituted turnstile port. They provide more relevant consistency evidence than simply clicking through a screen.

The evidence is still bounded. These reported results were obtained in the repository's documented test environment, not independently rerun as part of this guide. They do not prove a physical controller will behave like the test adapter. The Flutter evidence reports a successful Windows release build and static analysis with warnings/informational findings, while its test runner was blocked by Windows Application Control. A blocked test runner does not establish that every Flutter behavior passed. Nor does a successful build demonstrate that the complete deployed kiosk-to-physical-gate workflow was exercised.

The repository also reports a synthetic scan-timing experiment: 50 sequential service calls, mocked persistence, and a simulator delay of 120 ms, with P95 around 135.74 ms. That is useful for illustrating the service's control flow. It excludes real database, HTTP network, and physical hardware timing, so it cannot establish the two-second target at peak two-factory load. We would need representative concurrency, a deployed client/server path, database instrumentation, and real controller measurements for that claim.

A useful mental habit is to distinguish **design intent**, **implemented behavior**, and **verified behavior**. An ADR can describe the right solution without the full adapter existing. A code path can exist without a complete integration test. A synthetic test can pass without proving the production SLA. Those statements are not mutually contradictory; they describe different kinds of evidence.

At this point, we understand the main behavior. The next question is why the code is divided into these classes and interfaces rather than being one large service. That is where SOLID principles and design patterns become useful.

## 3. Understand the SOLID principles and design patterns through our code

### 3.1 Why principles and patterns are different

A design principle is a guideline for arranging responsibilities and dependencies. A design pattern is a recognizable solution structure that addresses a recurring problem. A framework mechanism is the tool we use to realize that structure.

For example, **Dependency Inversion** is a principle: high-level access rules should not be tied to a specific controller implementation. **Adapter** is a pattern: a class translates our application-facing contract to an external system's interface. **NestJS dependency injection** is the mechanism that supplies the selected implementation when `AccessScanService` is constructed. All three can support the same design, but they are not interchangeable terms.

It is also useful to remember that a class implementing an interface is not automatically a Strategy, Factory, or Adapter. We identify a pattern by the problem it solves and the way objects collaborate, not by the presence of the `interface` keyword.

SOLID was originally formulated around object-oriented design, but its ideas help organize services, controllers, repositories, and module interfaces too. Its aim is not to produce the maximum possible number of classes. Splitting everything into tiny files can make a system harder to understand. We apply these principles where there is a meaningful responsibility boundary or a concrete reason for something to vary.

### 3.2 SRP: give each responsibility a clear reason to change

The **Single Responsibility Principle** says a module or class should have one coherent responsibility, often expressed as one main reason to change. It does not mean a class must contain exactly one method. It means the methods should work together to serve one purpose.

Consider a service that handles access scans, builds attendance reports, imports offline history, and sends monthly HR batches. It may work initially, but a change to HR export formatting would require editing the same class used for gate entry. The tests and dependencies for unrelated work would become tangled. Over time, it would be difficult to tell which changes could affect the critical scan path.

The current backend separates those concerns. `AccessScanService` coordinates live access attempts. `AttendanceQueryService` retrieves events and summaries. `OfflineSyncService` validates and imports signed historical evidence. `LegacyOfflineSyncService` reconciles raw scan identities without creating new events. `HrExportService` prepares simulated monthly export responses. Each service now has a more focused reason to change.

This division also reflects the different reliability needs of the work. A gate scan needs a prompt, consistent decision and controlled physical dispatch. HR export needs durable eventual delivery in the full design. Offline import must validate signed historical evidence without actuating a gate. Those are related business features but different workflows. Their separation helps prevent a change to one workflow from silently changing another.

Does `AccessScanService` perfectly satisfy SRP? It still coordinates many operations: request claims, station checks, credential validation, event persistence, and dispatch. But its responsibility is the **live access transaction as a use case**. The detailed QR rules live in another provider, and the turnstile implementation is behind a port. It is reasonable for an application service to orchestrate collaborators as long as it does not take ownership of all their internal policies.

On the frontend, `DynamicQRController` manages the lifecycle of a dynamic presentation: loading it, refreshing it, checking expiry, and exposing UI state. `GateStationRepository` performs HTTP and response translation. The screen renders the result. This separation makes it easier to change the UI without rewriting the HTTP client, or to test expiry behavior without a real server.

What if we split every method into a separate service? That could create excessive forwarding classes and make the workflow hard to trace. SRP is about meaningful cohesion, not maximizing the count of components. We split when responsibilities vary independently and keeping them together creates concrete costs.

### 3.3 DIP: make high-level policies depend on contracts

The **Dependency Inversion Principle** says high-level policy should not be controlled by low-level implementation details. Both should depend on suitable abstractions. In simpler terms: a business rule should not need to know how a specific hardware vendor, database adapter, or HTTP package works.

Consider a version of `AccessScanService` that constructs `new TurnstileSimulatorAdapter()` itself. That service knows which turnstile implementation exists and how to create it. Integrating a different controller would mean editing access-processing code. Tests would also have to work around the hardcoded simulator.

Our code instead defines `ITurnstilePort` and a `TURNSTILE_PORT` provider token. `AccessScanService` calls `unlockTurnstile` through the port. `TurnstileModule` binds that token to `TurnstileSimulatorAdapter` using a NestJS provider registration. In a test, a deterministic implementation can be substituted. A future manufacturer-specific adapter could be bound through the same port, provided it preserves the expected behavior.

```text
AccessScanService       (business/application policy)
       |
       | depends on contract
       v
  ITurnstilePort        (unlock request / outcome contract)
       ^
       | implemented by
       |
TurnstileSimulatorAdapter / test adapter / future hardware adapter
```

The direction matters. The high-level service is not asking a concrete adapter to decide whether a person deserves entry. It determines the access decision and asks an external capability to carry out a command. The adapter handles the controller-facing mechanics.

A second example is QR validation. The scan service injects the narrow `ScanCredentialValidator` contract using `SCAN_CREDENTIAL_VALIDATOR`. `UserQRService` provides the implementation. It may delegate to the database credential component or to the legacy component, but `AccessScanService` does not need QR issuance and administration methods to validate one scan.

Authentication has similar boundaries. `AuthService` uses identity and token-session interfaces, while `JwtAuthGuard` depends on the smaller `AccessSessionReader` interface. Sequelize-backed providers perform the actual persistence work. This lets tests replace database access with controlled fakes while keeping the policy being tested intact.

DIP has a cost: interfaces and provider bindings introduce extra concepts a developer must follow. For a truly fixed, simple operation that is unlikely to change, direct dependency may be easier. We use a port where the boundary is meaningful: hardware, credential policy, authentication persistence, and selected frontend data sources.

DIP in this code is also **selective**. `AccessScanService` and the signed offline importer still depend directly on Sequelize models and transaction objects. A complete persistence-neutral domain core would require more work, especially to preserve row locking and atomic QR consumption. Claiming the entire backend follows pure hexagonal architecture would overstate what was implemented.

### 3.4 OCP: extend behavior without modifying the workflow every time

The **Open/Closed Principle** asks us to design components that can support useful extensions without repeated modification of stable policy code. "Open" means we can add behavior; "closed" means core behavior does not need to be rewritten for every new variant.

The turnstile boundary is a good example. If a second controller vendor is introduced, we should be able to add an adapter for that vendor and change the composition configuration. We should not need to edit the code that validates employees, stores access decisions, or correlates retries. That is a practical form of OCP.

But OCP does not mean zero changes anywhere. The application's wiring may change, new configuration may be needed, and the new adapter will require tests. We are trying to protect stable business policy from irrelevant implementation changes, not pretend the whole system is immutable.

A common misconception is that every `if` statement violates OCP. A stable business rule may naturally contain conditions. The useful question is: *Does introducing a new kind of external dependency repeatedly force us to edit unrelated code?* For controller vendors, an adapter boundary addresses that problem. For the present two QR compatibility modes, conditional delegation is adequate but less flexible than a formal Strategy family. Whether to refactor depends on how many credential behaviors we genuinely expect to support.

### 3.5 LSP: replacement must preserve meaning, not only method names

The **Liskov Substitution Principle** says a replacement implementation should work wherever the contract is expected, without violating the assumptions on which its callers depend. Type compatibility is only a starting point. The caller also relies on behavioral meaning.

Our turnstile port exposes `unlockTurnstile` with results such as `UNLOCK_CONFIRMED`, `MECHANICAL_FAULT`, and `TIMEOUT_UNKNOWN`. Suppose a new hardware adapter returns `UNLOCK_CONFIRMED` whenever its HTTP request is accepted by the controller, even though the controller has not yet confirmed an actual unlock. It may satisfy TypeScript's interface shape. Yet it changes what the result means to `AccessScanService`, which uses that result to persist `CONTROLLER_CONFIRMED`.

Or suppose an adapter silently retries an unlock after a timeout. The access service assumes a single controlled dispatch attempt, but the adapter may now issue multiple physical commands. Again, the method signature still matches while the architectural guarantee breaks.

This is why behavioral contracts matter. The repository includes shared turnstile contract tests that exercise a simulator and a deterministic test implementation with success, mechanical fault, and timeout cases. They check common result fields and timing semantics. These tests do not prove every possible real controller satisfies the contract, but they show how to turn abstract LSP reasoning into testable expectations.

LSP also helps explain why legacy QR and database-backed QR should not automatically be treated as interchangeable security strategies. The legacy mode has process-local replay tracking; database mode supports transactionally consumed presentations. If a caller assumes global single use across restarts, replacing the database validator with the legacy implementation would violate that assumption. To substitute implementations safely, the contract would need to express the guarantee they can both meet, or each mode would need its own explicitly defined scope.

There is a useful design lesson here. OCP makes replacement possible; LSP keeps replacement safe. Without the second principle, an extensible architecture can still be incorrect.

### 3.6 ISP: give each consumer only the capabilities it needs

The **Interface Segregation Principle** says consumers should not depend on operations they have no reason to use. A large interface makes every implementation responsible for methods that may be unrelated to its purpose.

Imagine that the scan service depended on an interface containing `generateQR`, `listCredentials`, `revokeCredential`, `validateCredential`, and `deleteEmployee`. The scan service needs only validation. The large interface unnecessarily couples it to administrative capabilities and makes a small test fake implement or stub methods that the scan never calls.

The actual `ScanCredentialValidator` interface exposes just `validateCredential`. Likewise, the bearer authentication guard uses `AccessSessionReader.hasActiveAccess()` instead of receiving an entire user/session management service. Authentication itself uses separate identity-reading and session-writing contracts. These boundaries communicate what each consumer is authorized to know and what it actually needs.

On the Flutter side, `DynamicQRSource` exposes `fetchDynamicQR`, while a separate `RecentGateEventsSource` concerns event retrieval. `ApiEndpointStore` exposes only reading and saving endpoint settings. The controller depends on a focused capability rather than a broad repository containing every station operation.

The principle does not require one interface per method in every case. Closely related operations can form a coherent interface. We separate interfaces when consumers have different needs, rates of change, or permission boundaries.

### 3.7 Adapter and Ports and Adapters: how we isolate external differences

We have already met the Adapter Pattern through the turnstile port. It deserves a closer distinction from the larger **Ports and Adapters** architectural approach, sometimes called Hexagonal Architecture.

A **port** describes a capability the application expects. An **adapter** connects that capability to a concrete technology. `ITurnstilePort` is our application-facing contract. `TurnstileSimulatorAdapter` is the current concrete adapter. A physical vendor adapter would translate the request into that vendor's API and translate the response into the port's outcome types.

Why not put vendor-specific code directly in the access service? Because a hardware protocol can change independently of employee authorization policy. It might use REST, a serial connection, a gateway, or proprietary status codes. The access service should remain concerned with the access decision and what the resulting controller outcome means.

Why not use a Strategy Pattern here? Both Adapter and Strategy can have interchangeable implementations, but their *intent* differs. Adapter solves an interface mismatch: it lets our application speak a stable language while external systems speak other languages. Strategy encapsulates alternative ways to perform a task. A controller integration may use both: a vendor adapter could internally select one of several retry or protocol strategies. Calling every adapter a Strategy, however, loses the important distinction.

Can we call the whole backend Hexagonal Architecture? Only with qualification. It uses port-and-adapter techniques at selected boundaries, while application services still know Sequelize and the database schema. A pure hexagonal core would isolate more persistence details. The current design takes the useful part of the approach where it gives the project measurable benefits.

### 3.8 Repository: keeping data access out of presentation code

The Flutter `GateStationRepository` is a straightforward example of the Repository pattern in its practical application-data sense. Screens and controllers should not construct HTTP requests and parse arbitrary response maps every time they need information. The repository centralizes API calls and translates responses into application models.

This does not mean it provides domain-independent storage or hides every API detail from every consumer. The same class performs several gate-related operations, and it implements the narrower `DynamicQRSource` contract for clients that need only dynamic QR retrieval. It is a concrete data-access abstraction in a feature-first Flutter application, not a claim that the entire project follows a textbook Domain-Driven Design repository model.

What if screens called Dio directly? For a tiny throwaway prototype, it would be fewer files. But error handling, endpoint configuration, request formatting, and response parsing would spread across widgets. Testing a controller would also require networking machinery rather than a small fake source. The repository is worthwhile because the application has several screens and workflows using the same backend.

### 3.9 Reactive state and the Observer idea

Flutter uses Riverpod to coordinate state. For example, `DynamicQRController` publishes loading, ready, expired, or error states. A widget watching that provider rebuilds when its state changes. Recent-gate-event providers also follow the selected station and request fresh data when their dependencies change.

This resembles the **Observer Pattern**: interested consumers react when the observed state changes. Riverpod implements the subscription and invalidation mechanics, so the application does not manually maintain a list of observer objects and call `notify()` on each one. It is accurate to say the frontend uses framework-managed reactive observation. It is less accurate to claim that the team hand-coded a classic GoF Observer implementation.

This matters for user experience and separation of concerns. The controller can calculate expiry and handle late responses without knowing exactly which widget renders the countdown. The UI can change its layout while still observing the same state. The trade-off is that reactive dependencies require care: changing an endpoint, user, or station can invalidate data that was valid for the previous context. The source includes explicit generation checks and endpoint-scoped authentication to address some of those risks.

The UI states are also useful to discuss as a **state-machine style of modeling**. They define what the screen can currently represent. However, a collection of state classes is not automatically an implementation of the GoF State Pattern, where behavior is delegated to interchangeable state objects. We should distinguish a state model from a specific design-pattern claim.

### 3.10 Strategy, Facade, and Abstract Factory: when should we introduce them?

These patterns appear in software architecture teaching because they solve real design problems, but they are often overclaimed in student projects. We should know both their intent and the evidence required to say we used them.

**Strategy** encapsulates alternative algorithms or policies behind a common contract. A payment system might select among different pricing strategies; a credential system could select among different independently defined validation strategies. Our `UserQRService` has **Strategy-like delegation**: it chooses database-backed or legacy credential behavior based on configuration and payload. This is not a fully normalized, independently injected strategy family. The methods and guarantees differ, and the service makes explicit conditional choices.

A formal `CredentialStrategy` interface and configuration-selected implementation could make sense if we expected several credential providers with the same documented guarantees. The benefit would be clearer extensibility and testability. The cost would be extra abstractions and a difficult contract-design question: what does "valid" mean if one provider supports durable single-use prevention and another only process-local tracking? Introducing Strategy before answering that question could hide a security difference rather than solve it.

**Facade** offers a simpler entry point to a complicated subsystem. If several other modules repeatedly needed to coordinate access processing, queries, and export preparation in a fixed workflow, an `AttendanceFacade` could present a small use-case API while delegating work to the specialized services. Our `AttendanceEventController` already routes HTTP operations to those services, and `UserQRService` unifies credential-facing operations across compatibility modes. They have **facade-like roles**, but neither is a strong reason to claim that a dedicated textbook Facade was formally implemented. Adding another facade now could create an unnecessary forwarding layer. It would be more useful if several consumers shared the same complex orchestration.

**Abstract Factory** provides an interface for creating *families of related objects* without tying the caller to concrete classes. Suppose each factory installed a different turnstile vendor and required a matching command adapter, status reader, configuration validator, and maintenance client. An Abstract Factory could ensure that those cooperating components came from the same vendor family. Our current system only needs one `ITurnstilePort` implementation selected through NestJS provider wiring. That is dependency injection, not a complete Abstract Factory. Creating a factory family for one simulator would add machinery without solving an existing problem.

The alternatives can be summarized this way:

| Design | Problem it primarily solves | Fit for this project |
| --- | --- | --- |
| Adapter | Translate between the application's contract and an external interface | Strong; the turnstile port and adapter are concrete examples |
| Strategy | Choose among interchangeable behaviors or algorithms | Present as a partial idea in QR delegation; a fuller abstraction requires common guarantees |
| Facade | Hide a complicated subsystem behind a simpler use-case interface | Plausible future option; controller/service organization is facade-like |
| Abstract Factory | Construct coordinated families of related implementations | Unnecessary for the current single turnstile port; useful with vendor families |
| Repository | Encapsulate persistence or API data access from its consumers | Present in Flutter repositories and Sequelize persistence adapters, with different scopes |
| Observer / reactive providers | Update interested consumers when state changes | Riverpod provides the reactive mechanism |

A final pattern deserves mention because it relates to our consistency story: the **Transactional Outbox**. Unlike Adapter or Strategy, it deals with reliable delivery to an external system. It would be a sensible pattern for future HR export: commit an event or export batch together with an outbox entry, then let a worker deliver it and record the acknowledgement. The report proposes this behavior, but the current `HrExportService` has not implemented it. We should be comfortable discussing a pattern we deliberately *would use* without claiming it already exists.

### 3.11 How the principles reinforce each other

The strongest SOLID explanation in our project is not five unrelated definitions. It is one design chain.

We want live access processing to remain independent of the turnstile vendor. **DIP** motivates a port rather than a direct concrete dependency. The **Adapter Pattern** gives us a way to implement that port for the simulator or a future controller. **OCP** means that adding an adapter should leave the stable access policy intact. **LSP** requires the new adapter to preserve the behavioral meaning of confirmed, failed, and unknown outcomes. **ISP** keeps the port limited to the command the scan service actually needs. **SRP** keeps the hardware translation separate from access authorization and event persistence.

These ideas fit together because they all address one practical concern: changes in external controller technology should not corrupt the rules that decide and record access. That is a better way to demonstrate architectural understanding than attaching a different label to every class.

The same reasoning applies to Flutter. The dynamic QR controller has a coherent responsibility (SRP), depends on a focused source interface (ISP and DIP), can be tested with a fake source (replaceability), and publishes state through Riverpod rather than directly manipulating widgets (reactive separation). We should still judge each abstraction by whether it makes an actual change or test easier, not simply by whether it can be associated with a SOLID acronym.

## 4. Evaluate the design and learn to defend a decision

### 4.1 An architecture decision is always made under assumptions

It is tempting to look for the "best" architecture style or pattern as if one answer applied everywhere. In practice, design decisions depend on the system's workload, failure consequences, operating environment, available team skills, and the cost of changing the system later.

Our Modular Monolith choice assumes a relatively focused scope: two factories, a small team, one core backend, a shared transactional database, and a scan workflow that benefits from local consistency. It also assumes that the organization does not currently need to release identity, access processing, and reporting as independently operated products.

Change those assumptions and the answer can change. Imagine TMC expanding to many regions with local operations teams and very different reporting loads. One large process might become an operational bottleneck, especially if exports and analytics compete with gate scans. We might then isolate reporting into a worker or separate service while keeping transaction-sensitive gate logic together. That would be an incremental architectural change, not necessarily an immediate conversion of every module into a microservice.

This is a useful way to compare styles. The question is not whether Microservices are more modern. The question is whether independent deployment, ownership, and scaling would outweigh the extra network boundaries and distributed consistency work. If they would, a service split becomes justified. If they would not, keeping the core local is simpler and may be safer.

A similar argument applies to databases. PostgreSQL works well here because one-time QR consumption and request claims benefit from transactions, row locks, and uniqueness constraints. A distributed key-value store could offer other scaling properties, but it would need equally clear atomicity semantics for the exact operations we care about. Switching databases merely to use a fashionable technology would put a known integrity mechanism at risk without an identified benefit.

### 4.2 Test an alternative by following a failure, not by listing advantages

Suppose someone proposes, "Why don't we automatically retry any turnstile timeout? It would make the system more reliable."

That proposal sounds reasonable if we think of unlock as an ordinary HTTP request. But the timeout tells us only that the caller did not receive a definitive result. The physical action might already have happened. Retrying could create a second pulse. The current design records uncertainty and avoids automatic re-actuation after dispatch is claimed.

Does that make automatic retry always wrong? No. If the vendor supplies an **idempotent command API** that accepts a stable event ID and guarantees duplicate submissions cannot cause additional unlocks, the calculation changes. We could consider a retry policy with bounded attempts, durable state, and a well-defined controller acknowledgement protocol. A change in the external contract would justify revisiting ADR-003.

Now suppose someone proposes using a message queue for turnstile dispatch. A queue could decouple the HTTP request from a slow controller, and a durable worker could survive application restarts. But it introduces new questions. How fast does the kiosk need to receive a final answer? What happens if the queue delivers the message twice? How does the worker avoid two physical unlocks when the controller lacks an idempotent command ID? A queue can improve durability of intent, but it does not solve uncertain physical side effects by itself.

Or consider a proposal to accept every offline scan and validate it after reconnecting. That improves the appearance of offline availability, but retrospective validation cannot always recreate the policy that existed at scan time, and a raw client timestamp is not trustworthy evidence. The current signed offline-import model provides a stronger trust boundary, though it requires a provisioned edge signer and a durable journal. The better design depends on which matters most: continued local entry, immediate central revocation, resistance to forged attendance, and the cost of operating secure edge devices. No design can maximize all of them without additional infrastructure.

These examples suggest a useful habit: when evaluating an alternative, imagine the precise moment a network call, process, database transaction, or physical device fails. The failure path often reveals more than the success-path diagram.

### 4.3 What would make us change specific patterns?

If TMC replaces its simulated turnstile with one real vendor, the **Adapter Pattern** still fits. We add a concrete adapter and verify that it maps the vendor's responses into the existing port semantics. If the vendor cannot distinguish "command received" from "unlock confirmed," we may need to strengthen or revise the port contract before calling the implementation substitutable.

If TMC supports several hardware vendors with different associated capabilities, a single adapter interface might become too narrow. We could add separate ports for health monitoring, configuration, and command dispatch, or use an **Abstract Factory** to assemble compatible components for each vendor. The choice depends on whether those objects must be created as a coordinated family. A factory is useful when object construction itself is a recurring consistency problem; it is overengineering when there is only one implementation to wire.

If TMC adds multiple credential methods, such as QR, NFC, and an employee badge, a more formal **Strategy Pattern** may become useful for credential interpretation and validation. But the strategies would need a common output contract with precise security semantics. We should not hide major assurance differences behind a generic `isValid` flag. Some credential types may require separate challenge-response flows or stronger device guarantees, so the strategy boundary might need to be drawn at a higher level.

If client code starts repeating the same multi-service coordination for station setup, access-event retrieval, and auditing, a **Facade** may simplify the public use-case API. If each operation already has a straightforward controller-to-service relationship, another facade would mainly create indirection. Patterns should be introduced in response to recurring pain, not to satisfy a checklist.

If live scan and signed import became fully independent persistence domains, we might introduce stricter repositories or unit-of-work abstractions to isolate database technology. The present direct use of PostgreSQL/Sequelize helps express transactions and locks explicitly. A more abstract design is worthwhile only if it preserves the same guarantees and provides enough testability or portability to justify the complexity.

### 4.4 The current limitations are part of the design conversation

A strong architectural explanation should not conceal unfinished integrations. The relevant distinctions are straightforward:

| Concern | What the current source supports | What would be needed for a stronger production claim |
| --- | --- | --- |
| Online request consistency | Durable request claims, transactional QR consumption and access-event persistence, conditional dispatch claim | Deployment testing under real concurrency and controller conditions |
| Dynamic QR | Short-lived, signed, single-use database presentations | Secure key operations, clock monitoring, operational provisioning and rotation |
| Physical gate | Simulator and a defined turnstile contract | Vendor adapter, physical acknowledgement semantics, failure testing |
| Live kiosk authentication | Validated station configuration and QR credential, but no device guard on scan API | Authenticated station identity, scoped credentials, revocation and replay protection |
| Offline Flutter queue | Endpoint- and station-scoped in-memory raw requests, safe reconciliation | Durable local journal and secure autonomous edge decision/evidence generation |
| Signed offline import | Ed25519 verification, policy checks, persistent deduplication | Trusted edge signer, protected keys, durable sequence journal and end-to-end field tests |
| HR export | Monthly raw-event query and simulated acknowledgement | Persistent outbox, real HR adapter, stable retry identity and external deduplication |
| Performance | Reported synthetic sequential timing and backend test evidence | Representative two-factory end-to-end load testing, including database and hardware |
| Recovery and deployment | One core deployment boundary and database-backed request state | Verified hosting, backup/restore, availability topology, monitoring and site outage behavior |

None of these limitations requires us to dismiss the project. They tell us what the current prototype demonstrates and where more engineering work would be needed. For example, we can defend the consistency approach while acknowledging that the physical controller is still simulated. We can explain why signed offline evidence is safer than trusting raw uploads while admitting that the complete signed edge client is not present.

There is also a distinction between a missing component and an intentional decision. The raw offline sync service intentionally refuses to create attendance from unauthenticated historical scans. The durable edge journal, by contrast, is a proposed component that has not yet been implemented in Flutter. The first reflects a security policy; the second is an implementation gap relative to the target architecture. Mixing them together would obscure the actual design.

### 4.5 How to reason through an unfamiliar architecture question

When someone challenges a design, you do not need a memorized paragraph. Start by identifying the requirement behind the challenge.

Suppose the question is, "Why not use Microservices?" First identify what independent services would improve: separate scaling, release ownership, isolation of certain workloads. Then identify what they complicate in this system: atomic coordination of credential consumption, request claims, and event persistence. Explain why the current requirements favor a shared transactional boundary, then state what future growth or organizational change might justify revisiting the split.

Suppose the question is, "Why use an interface if you currently have only one turnstile simulator?" The interface is justified by a genuine external-system boundary. Hardware protocols vary independently of access policy, and the simulator is intended to be replaced. The port also makes it possible to exercise controller outcomes in tests. But a stable interface must include behavioral meaning; otherwise a real adapter could compile while breaking safety assumptions. That answer connects DIP, Adapter, OCP, and LSP without reciting their definitions.

Suppose the question is, "Why not accept offline scans and check them later?" The answer starts with the trust model. Without a trusted local decision and protected evidence, a backdated raw request cannot establish who was eligible or whether an unlock happened. Our backend accepts already committed live requests for reconciliation and signed evidence through a separate historical-import route. It deliberately avoids turning unsigned uploads into new approved events. Full offline gate operation would require a secured edge agent with a durable journal and bounded policy validity.

Suppose the question is, "Does a JWT mean your QR is safe?" The signature protects authenticity, but not automatically replay, current employee eligibility, or gate authorization. The database-backed implementation uses a short lifetime, a stored `jti`, transactional single-use consumption, active credential and employee checks, and then gate context. Even with those controls, a captured token might be presented before the legitimate holder uses it, so QR possession remains a practical security consideration. That answer shows why security is a system of controls rather than one algorithm.

Suppose the question is, "Did you achieve the performance requirement?" We can distinguish the target from the evidence. The requirement is a two-second kiosk response under a specified peak workload. The documented synthetic benchmark measures a narrower service-level scenario with mocked persistence and simulated controller delay. Therefore it does not establish the deployed two-second SLA. The next verification step would be a representative end-to-end load test. Saying exactly what has been measured is more credible than stretching a small benchmark into a production guarantee.

The common reasoning pattern is simple: **state the requirement, explain the chosen mechanism, compare one realistic alternative, identify its failure or cost, and say when you would reconsider**. Use that as a way of thinking, not as a script you must speak word for word.

### 4.6 The design in one connected explanation

TMC needs to control access at two factories and preserve raw attendance evidence even when requests are repeated or external systems fail. We chose a Modular Monolith because the core scan workflow benefits from local coordination and PostgreSQL transactions, while the team does not currently need the operational independence of Microservices.

When a scan arrives, the backend checks the station and credential, establishes an idempotent request identity, and commits the access decision with the QR presentation's single-use state. It then claims a controller dispatch attempt separately, because a database transaction cannot roll back a physical unlock. A timeout remains an uncertain controller outcome rather than triggering an unsafe automatic retry.

The code uses focused application services so live access processing, queries, offline import, and HR export can evolve for different reasons. It uses ports and adapters where external implementations are expected to vary, particularly turnstile control and credential validation. Those choices support DIP and OCP, while LSP requires replacement implementations to preserve behavioral contracts and ISP keeps those contracts focused. Flutter applies similar separation through controllers, repositories, narrow data sources, and reactive providers.

The system also has clear boundaries. The database-backed dynamic QR flow is stronger than the legacy demonstration mode. Signed offline import is different from the Flutter raw queue, and the current queue is not a durable autonomous edge agent. HR delivery and the physical turnstile remain simulated. The latest tests support particular transaction and API behaviors, but they do not establish full production hardware performance or operational resilience.

If the requirements change, we would revise the design where the new pressure actually appears. More independent reporting scale might justify a separate worker or service. Multiple controller vendors might justify additional adapters or a factory family. Genuine offline gate availability would require a trusted, durable edge component. We would preserve the core invariant through those changes: an access attempt must have a trustworthy identity and recorded decision, and uncertain physical side effects must never be treated as if they were ordinary retryable database writes.

---

### Source trail for further reading

The explanations above are grounded in the Milestone 2 report and the uploaded source snapshot. These are useful places to return to if you want to verify a mechanism or trace a concrete example. Paths are relative to the corresponding repository root.

| Topic | Main source files |
| --- | --- |
| System requirements, views, ADRs, architectural alternatives | Milestone 2 report, Sections 1 to 7 |
| Live scans, transaction, idempotency, controller dispatch | `backend/src/modules/attendance-event/access-scan.service.ts`, `scan-request-fingerprint.ts` |
| Database claims and audit records | `backend/sequelize/migrations/010-create-access-events.js`, `011-create-access-scan-requests.js`, `012-add-turnstile-dispatch-claim.js` |
| Dynamic and legacy QR | `backend/src/modules/user-qr/sequelize-qr-credentials.ts`, `legacy-qr-credentials.ts`, `user-qr.service.ts` |
| Turnstile port, adapter, substitutability | `backend/src/adapters/turnstile/turnstile.port.ts`, `turnstile-simulator.adapter.ts`, `turnstile.contract.spec.ts` |
| Offline modes | `backend/src/modules/attendance-event/offline-sync.service.ts`, `legacy-offline-sync.service.ts`, `offline-evidence.ts` |
| Authentication ports and guards | `backend/src/modules/auth/auth-persistence.port.ts`, `sequelize-auth-persistence.ts`, `guards/jwt-auth.guard.ts` |
| HR export | `backend/src/modules/attendance-event/hr-export.service.ts` |
| Flutter scan, queue and QR UI logic | `frontend/lib/features/gate_station/presentation/providers/gate_station_provider.dart`, `dynamic_qr_controller.dart`, `frontend/lib/features/gate_station/data/gate_station_repository.dart` |
| Flutter endpoint and bearer isolation | `frontend/lib/core/config/api_endpoint.dart`, `scoped_access_token.dart`, `frontend/lib/core/network/dio_client.dart` |
| Backend verification and limitations | `backend/docs/architecture/M2_INTEGRATION_FIX_EVIDENCE.md`, `backend/test/attendance-postgres.e2e-spec.ts` |
| Detailed SOLID evidence | `backend/docs/architecture/SOLID_BACKEND_EVIDENCE.md`, Milestone 2 report, Section 8 |

The most useful way to study this guide is to pause after a difficult decision and try to explain it without the page in front of you. Then change one assumption: the network fails, a new factory is added, the controller vendor changes, or the original database disappears. If you can explain how that change affects the design and why, you understand the architecture rather than merely remembering its terminology.
