# CONN-PROSPECTOR-CONNECTOR — Research

## Grounding

- Open map query service (`CONN-PROSPECTOR-CONNECTOR-R001.1`): a public instance names about 10,000 requests and 1 GB per day as acceptable, a default timeout of 180 s and a default size of 512 MiB, and answers 429 or 504 under load (project documentation, read 2026-12-21).
- Open map data (`CONN-PROSPECTOR-CONNECTOR-R003.4`): open database licence with attribution and share-alike (copyright page and layers guideline of the project, read 2026-12-21).
- Open data interface of registries (`CONN-PROSPECTOR-CONNECTOR-R001.2`): an application token in the header `X-App-Token` gives an own limit, and the answer 429 marks throttling (developer documents, read 2026-12-21).
- Place service (`CONN-PROSPECTOR-CONNECTOR-R001.4`): the policy allows keeping place ids without an end, positions for up to 30 days, no bulk collection, and requires attribution (policy page, read 2026-12-21).
- Rules on sending: MEDULLA-BUSINESS-OPS-R010.2 and MEDULLA-BUSINESS-OPS-R010.3 hold the researched legal limits; this connector sends nothing.

## Assumptions

- A-1: A public instance of the query service accepts 1,000 queries per day from one household. Status: decided D-2. Decision: the cap is one tenth of the named volume, and an own instance may raise it.
- A-2: A registry data set may be kept. Status: decided D-3. Decision: the operator records licence and terms date per data set, and a set without them is refused.
- A-3: A shown personal business address may be used. Status: decided D-4. Decision: it is kept with a mark, and the host asks the person for each use.

## Gap sweep

- crud: n/a: the connector keeps no record
- consumers: `CONN-PROSPECTOR-CONNECTOR-R004.4`
- config: `CONN-PROSPECTOR-CONNECTOR-R002.5`
- docs: `CONN-PROSPECTOR-CONNECTOR-R004.3`
- observability: `CONN-PROSPECTOR-CONNECTOR-R002.5`
- security-privacy: `CONN-PROSPECTOR-CONNECTOR-R003.5`
- performance: `CONN-PROSPECTOR-CONNECTOR-R001.1`
- deploy: `CONN-PROSPECTOR-CONNECTOR-R005.2`
- non-goals: n/a: no message, no campaign, no score of a person and no store

## Contradictions

- same-repo: none found
- cross-repo-index: none found
- constitution: none found
- ecosystem-boundaries: none found

## Decisions

- D-1: The connector is read-only, and the host gate is the only way to a send.
- D-2: The daily cap at a public query instance is 1,000.
- D-3: Registries are settings and never code, so no authority is named.
- D-4: A shown personal address carries a mark.
- D-5: The place service is off until the operator accepts its price and terms.

## Alternatives

- Buying contact lists. Rejected: the origin and the consent of a contact cannot be shown.
- Collecting from commercial directories. Rejected: their terms forbid it.
- Guessing addresses from a name and a domain. Rejected: the address was never shown, and wrong ones harm the sender.

## Review

- Author: spec group home
- Reviewer: spec writer group evolve, not an author of this spec; every row, the research and the seams were read on 2026-12-22.
- R-1: The rule on persons did not name the marked business address as its exception. Closed by: CONN-PROSPECTOR-CONNECTOR-R003.3
