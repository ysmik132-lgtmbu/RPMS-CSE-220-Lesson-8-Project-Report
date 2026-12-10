# UML Design (Report Section 12 – V-1.0)

All diagrams were drawn in draw.io (diagrams.net). Editable sources are the `.drawio` files in `design/V-1.0/`; the PNG images are exported from them.

## 12.1 Use Case Diagram

### D-UC-01 – RPMS Overview
[Insert use-case-diagram-1.png]

Shows the three actors (Tenant, Property Owner, Administrator) and the main functions each can use. All three roles are associated with *Log in*.

### D-UC-02 – Rental, Payment and Maintenance
[Insert use-case-diagram-2.png]

Zooms in on the rental process, showing how the use cases depend on one another through `«include»` and `«extend»`.

### Notation used
| Notation | Meaning in RPMS |
|---|---|
| Stick figure (actor) | A role outside the system: Tenant, Property Owner, Administrator. |
| Oval (use case) | One function the system offers, e.g. *Search properties*. |
| Rectangle (system boundary) | Separates what RPMS does (inside) from the actors (outside). |
| Solid line (association) | The actor takes part in that use case. |
| Dashed arrow `«include»` | The base use case always uses the other one. *Submit rental application* includes *Log in* and *Validate application details*. |
| Dashed arrow `«extend»` | Optional behaviour added only on a condition. *Create rental agreement* extends *Approve or reject application* only when the application is approved. The arrow points to the base use case. |

## 12.2 Class Diagram

### D-CL-01
[Insert class-diagram.png]

Shows nine classes. `Owner`, `Tenant` and `Administrator` specialise `User`. An owner manages properties, a tenant submits applications, a property receives them, and an approved application leads to a rental agreement, which has payment records. A property and a tenant are both linked to maintenance requests.

### Notation used
| Notation | Meaning in RPMS |
|---|---|
| Class box, three compartments | Name at the top, attributes in the middle, operations at the bottom. |
| `-` / `+` | Private attribute / public operation. |
| Solid line (association) | A relationship between classes, labelled with its verb (*manages*, *submits*, *receives*, *leads to*, *has*, *reports*). |
| Multiplicity (`1`, `0..*`, `0..1`) | How many objects can be linked. One Owner manages 0..* Properties; one RentalApplication leads to at most one RentalAgreement. |
| Hollow triangle arrow (generalization) | "Is a" relationship. Tenant, Owner and Administrator inherit the attributes and operations of User. |

## 12.3 Sequence Diagram

### D-SQ-01 – Rental application and owner decision
[Insert sequence-diagram-1.png]

The tenant submits an application. RPMS validates it and, if valid, stores it with status *Pending*; otherwise it returns an error. The owner then views applications, approves or rejects one, and the new status becomes visible to the tenant.

### D-SQ-02 – Tenant views payment history
[Insert sequence-diagram-2.png]

The tenant requests payment history. RPMS checks authorization and either returns only that tenant's records or denies access.

### Notation used
| Notation | Meaning in RPMS |
|---|---|
| Box at the top + dashed vertical line (lifeline) | One participant (Tenant, RPMS System, Database, Property Owner) and its life during the interaction. Time runs downward. |
| Narrow rectangle (activation bar) | The period when a participant is processing a request. |
| Solid arrow with filled head | A message or call, e.g. `submitApplication(...)`. |
| Dashed arrow with open head | A return message or response, e.g. `applicationSaved`. |
| Looping arrow on one lifeline | A self-message, e.g. `validateApplication()`. |
| `alt` frame with dashed divider | Alternative paths chosen by a condition: `[details valid]` / `[details invalid]`, `[authorized]` / `[not authorized]`. |

## 12.4 Activity Diagram

### D-ACT-01 – Tenant rental journey
[Insert activity-diagram-1.png]

From start, the tenant registers or logs in, searches, views details and checks availability. If unavailable they search again; otherwise they apply, wait for the owner, and either receive a rejection or an approval that leads to rental agreement preparation.

### D-ACT-02 – Submit and resolve a maintenance request
[Insert activity-diagram-2.png]

The tenant logs in and enters a description (blank descriptions are rejected). The system saves the request as *Open*, the owner moves it through *In Progress* to *Resolved*, and the tenant confirms. If the issue is not fixed the request is reopened; otherwise it is closed.

### Notation used
| Notation | Meaning in RPMS |
|---|---|
| Filled black circle | Initial node: where the process starts. |
| Circle with inner filled dot | Final node: where the process ends (there are two ends in D-ACT-01, approved and rejected). |
| Rounded rectangle | An action, e.g. *Submit rental application*. |
| Diamond (decision) | A branch with guard labels such as *Yes / No* or *Approved / Rejected*. |
| Arrow | Control flow: the order in which actions happen. |
| Arrow looping back | Repetition, e.g. searching again when a property is unavailable, or reopening an unresolved request. |

## Export note
In draw.io: **File → Export as → PNG** (tick *Transparent background* off, Border 10) and save as `use-case-diagram-1.png`, `use-case-diagram-2.png`, `class-diagram.png`, `sequence-diagram-1.png`, `sequence-diagram-2.png`, `activity-diagram-1.png`, `activity-diagram-2.png` in `design/V-1.0/`.
