# CONN-PROSPECTOR-CONNECTOR — Organizations that may need an offer

Owner: prospector-connector. Cross-repo IDs: see [contracts](contracts/).

## Purpose and user stories

Find organizations in an area that may need a service, with business facts, their origin and their licence. Hand the chosen ones to the customer system. The connector contacts nobody. Consent, opt-out and the approval of each send belong to the engine and the host.

## Delivery mapping

Component: prospector-connector
Part: conn.business.prospector — Prospect search

## User Scenarios & Testing

### User Story 1 - Find organizations (Priority: P1)

The owner of a small business looks for shops in a town that have no website.

**Acceptance Scenarios**:

1. **Given** a category and an area, **When** the owner searches, **Then** at most 500 organizations return with origin (`CONN-PROSPECTOR-CONNECTOR-R002.1`).
2. **Given** the same shop in two sources, **When** the website host is equal, **Then** one candidate keeps both sources (`CONN-PROSPECTOR-CONNECTOR-R002.2`).

### User Story 2 - Check one candidate (Priority: P2)

The owner wants the shown contact of one shop.

**Acceptance Scenarios**:

1. **Given** the read page of the shop, **When** its contacts are attached, **Then** each contact names its page (`CONN-PROSPECTOR-CONNECTOR-R001.3`).
2. **Given** a paid place service, **When** one candidate is checked, **Then** only the place id is kept (`CONN-PROSPECTOR-CONNECTOR-R001.4`).

### User Story 3 - Hand over (Priority: P1)

The owner chooses ten shops for the customer system.

**Acceptance Scenarios**:

1. **Given** ten chosen candidates, **When** the handoff runs, **Then** it returns their prospect records and writes nothing (`CONN-PROSPECTOR-CONNECTOR-R002.4`).

### Edge Cases

- A registry lists a closed business: it returns as inactive and the default search leaves it out (`CONN-PROSPECTOR-CONNECTOR-R002.1`).
- An organization shares a phone with another one: both become one candidate that keeps both names, and the person sees both before the handover (`CONN-PROSPECTOR-CONNECTOR-R002.2`).
- A site shows only a personal address: it is kept with the mark `person` and the host decides (`CONN-PROSPECTOR-CONNECTOR-R001.3`).

## Requirements

- **FR-001**: Open sources answer in one record shape. Rows: `CONN-PROSPECTOR-CONNECTOR-R001`.
- **FR-002**: Candidates are clean, explained and handed over without a send. Rows: `CONN-PROSPECTOR-CONNECTOR-R002`.
- **FR-003**: Collection is lawful, and nobody is contacted. Rows: `CONN-PROSPECTOR-CONNECTOR-R003`.
- **FR-004**: The pack, the agent and the capability make the connector usable. Rows: `CONN-PROSPECTOR-CONNECTOR-R004`.
- **FR-005**: One declaration makes the connector and one image runs it. Rows: `CONN-PROSPECTOR-CONNECTOR-R005`.

## Success Criteria

- **SC-001**: The served surface holds no write tool. Rows: `CONN-PROSPECTOR-CONNECTOR-R003.1`.
- **SC-002**: Every field has an origin. Rows: `CONN-PROSPECTOR-CONNECTOR-R002.3`.
- **SC-003**: No log holds a contact value. Rows: `CONN-PROSPECTOR-CONNECTOR-R003.5`.

## Assumptions

- The operator checks the terms of each registry before it is configured.
- The rules on a send are rows of the engine and the host.
- The first release serves e-mail outreach; calls and texts stay with the person.

## Why a new spec

The specs of the fleet connectors were searched on 2026-12-21 for prospects, leads, registries and map data. The customer connector stores prospects and does not find them. None owns the search in open sources.

## Scope and interfaces

In scope: three declared systems, the contact mapping, five tools, one agent and two skills. Out of scope: messages, campaigns, consent, suppression, scoring of people and a store of prospects.

## Overlap check

Considered: `twenty-mcp` (stores prospects and drafts), `listmonk-api` (sends approved campaigns), `webarchiver` (reads one public page) and `cornucopia-connector` (stores and farms for a purchase, without contact rules). None searches organizations by category and area with origin and licence, so this connector does.

## Cross-connector use cases

The candidates join with the classes of other fleet connectors.

### CQ-1 Which candidates are already customers or opted out?

- Join keys: prospector-connector serves ProspectCandidate with website host and phone, twenty-mcp serves Prospect and SuppressionEntry
- OWL: ProspectCandidate subClassOf Prospect; the engine links two prospects over an equal website host
- SHACL: a SuppressionEntry holds one channel, one digest and one date
- UQL: MATCH (:SuppressionEntry) WHERE suppressionDigest = $digest

### CQ-2 Which campaign brought won work?

- Join keys: listmonk-api serves Campaign with its prospects, twenty-mcp serves Opportunity, erpnext-agent serves Quotation with the opportunity id
- OWL: OutreachMessage and Campaign are core classes; Opportunity and Customer are core classes
- SHACL: an OutreachMessage names one campaign
- UQL: MATCH (:Campaign) WHERE name = $campaign

### CQ-3 Where was this contact shown?

- Join keys: prospector-connector serves Origin with a page address, webarchiver serves WebPage with the same address and read time
- OWL: ContactPoint collectedFrom is the page address that WebPage holds
- SHACL: a ContactPoint without collectedFrom and collectedAt refuses
- UQL: MATCH (:ContactPoint) WHERE collectedFrom = $page

## Traceability

| Label | Rows | Design section | Test ID | Evidence |
|---|---|---|---|---|
| FR-001 | `CONN-PROSPECTOR-CONNECTOR-R001` | [plan.md](plan.md#phase-1-design) | T-001 |  |
| FR-002 | `CONN-PROSPECTOR-CONNECTOR-R002` | [plan.md](plan.md#phase-1-design) | T-002 |  |
| FR-003 | `CONN-PROSPECTOR-CONNECTOR-R003` | [plan.md](plan.md#phase-1-design) | T-003 |  |
| FR-004 | `CONN-PROSPECTOR-CONNECTOR-R004` | [plan.md](plan.md#phase-1-design) | T-004 |  |
| FR-005 | `CONN-PROSPECTOR-CONNECTOR-R005` | [plan.md](plan.md#phase-1-design) | T-005 |  |
