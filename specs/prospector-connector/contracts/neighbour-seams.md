# Contract — prospector-connector and its neighbours

Provider: arbora ARBORA-BUILTIN-R090.1
Provider: arbora ARBORA-BUILTIN-R090.6
Provider: arbora ARBORA-OPS-R200.2
Provider: twenty-mcp CONN-TWENTY-MCP-R004.2
Provider: webarchiver CONN-WEBARCHIVER-WEB-SOURCE-R020.2
Provider: medulla MEDULLA-BUSINESS-OPS-R010.1
Provider: medulla MEDULLA-BUSINESS-OPS-R010.2
Provider: medulla MEDULLA-BUSINESS-OPS-R010.5
Provider: medulla MEDULLA-SRC-AUTH-R014.2
Provider: scion-sdk SCION-CONNECTOR-BUILDER-R063.1
Provider: scion-sdk SCION-CONNECTOR-BUILDER-R063.2
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.2
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.3
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.7
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.13
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.18
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R995.2
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R001.1
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R001.2
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R001.3
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R001.4
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R002.1
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R002.2
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R002.3
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R002.4
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R002.5
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R003.1
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R003.5
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R004.1
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R004.2
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R004.4
Consumer: prospector-connector CONN-PROSPECTOR-CONNECTOR-R005.1

## Wire shape

The page reader returns shown contacts, and the host hands them to `prospector_attach_contacts`. The host hands the result of `prospector_handoff` to the prospect write of the customer connector after the match question of the engine. The connector calls none of them.

## Refusal codes

The connector returns its own codes from requirements.md. The engine and the host own `WRITE_TARGET_*`, `WRITE_NOT_AUTHORITY`, `PLACE_VALUE_REFUSED` and `MIRROR_WRITE_INVALID`.

## Authoritative types

The core ontology of the engine for the classes. `DataLocation`, `ConnectorDeclaration` and the sensitive result mark of the connector SDK.

## Test vectors

`tests/test_questions.py` and `tests/test_content.py` (both new) hold the prospect shape, the keys and invented records.
