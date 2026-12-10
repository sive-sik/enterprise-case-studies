# Supplier verification — Power Platform case study

## Business requirement
Provide a responsive interface for supplier verification and exception handling, with clear validation and actionable error messages.

## Contributions
Power Apps screens, SharePoint-backed exception results, validation and preparation for SAP RFC status checks. Integration troubleshooting is not represented as a completed production fix.

## Reference architecture (conceptual)
```mermaid
flowchart LR
 A[Power Apps] --> B[SharePoint]
 A --> C[Integration layer]
 C --> D[On-premises gateway]
 D --> E[SAP RFC]
```
The diagram describes a possible integration boundary, not verified production topology.

## Verification plan
Test valid and invalid supplier identifiers, empty results, duplicate records, unavailable SAP service, timeout, permission denial and retry. Validate gateway connectivity, connector configuration and authorised RFC access with the system owner. Never expose credentials or internal addresses.

## Security
Least privilege, server-side authorisation, audit logging and synthetic test records. No production data or client code is included.
