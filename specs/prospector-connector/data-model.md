# CONN-PROSPECTOR-CONNECTOR — Data model

Governing spec: [spec.md](spec.md). Rows: [requirements.md](requirements.md).

## Records

| Record | Core class | Required fields |
|---|---|---|
| `ProspectCandidate` | `:Prospect` | name, category, keys, origins |
| `OpenMapOrganization` | `:Organization` | element id, name, licence, read time |
| `RegistryOrganization` | `:Organization` | registration number, data set, legal name, status |
| `ContactPoint` | `:ContactPoint` | channel, value, page, read time, mark `role` or `person` |
| `Origin` | the properties `:collectedFrom`, `:collectedAt`, `:collectionTerms` | source, source id, licence, read time |

## Keys

| Key | Form | Strength |
|---|---|---|
| website host | host in lower case without `www` | strong |
| phone | international form | strong |
| registration number | data set and number | strong |
| name with postal code | normalized text | weak |
