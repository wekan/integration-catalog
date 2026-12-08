---
SPDX-FileType: DOCUMENTATION
SPDX-License-Identifier: AGPL-3.0-only
SPDX-FileCopyrightText: 2026 Univention GmbH
---

# Univention Nubus Integration Catalog

## About

The Integration Catalog shows which products work with Univention Nubus and UCS, who stands behind each integration, and where to find out how to set it up. It is published on the Univention website: https://www.univention.de/produkte/integration-catalog/

This repository holds the content of the catalog. Every entry on the website comes from a file in this repository.

The catalog serves two kinds of readers. Decision makers check whether an integration for a product is listed and who offers it. Technical admins find a link to the setup guide or the public source, and see what the integration covers, for example single sign-on or user lifecycle.

## Status

The catalog is live. Please note:

* Univention does not test, certify or support integrations from other providers. The content of an entry comes from its provider.
* The catalog is not complete. An integration can exist without being listed here.
* The catalog is not a live copy of the Univention App Center. App Center apps were taken over at one point in time, so the catalog can differ from the current state of the App Center.

## How to get listed

There are two ways. Both ask for the same information.

1. Fill in the entry request form: https://www.univention.com/integration-catalog-request-entry/ (German: https://www.univention.de/integration-catalog-antragsformular/)
2. Open a pull request in this repository. The steps are in [CONTRIBUTING.md](CONTRIBUTING.md).

A new entry can be accepted when it meets these criteria:

* The integration works with Nubus or UCS now, not only as a plan. This is stated by whoever built or documented the integration.
* Readers can find out how to set it up. The entry links to a setup guide or to the public source of the integration.
* The entry text does not say that Univention supports, maintains or certifies the integration, unless this has been agreed with Univention.
* The request is complete: a logo you may share, a short text in English and German that a non-technical reader understands, and the integration type and capabilities chosen from the lists in the definitions directory.

The product manager for ISV integrations at Univention decides whether an entry is accepted.

## Three kinds of entry

The kind depends on who stands behind the integration. It decides what the "Provider" box on the entry page shows.

* Entry from a vendor, partner or ISV: the box shows the provider and a contact. Questions about the integration go to the provider.
* Univention entry: for integrations that Univention builds and maintains itself, for example the OX Connector.
* Community entry: for integrations built or documented by someone other than the product vendor or Univention, for example a community member or an open-source project that bundles several products. The box shows "community" and no contact. The entry links to the project or the public source.

Community entries are welcome. They are marked as community entries on the website.

## Keeping entries up to date

The provider is responsible for keeping its entry up to date. It can ask to change or withdraw the entry at any time, with a pull request or by contacting Univention. Community entries have no provider, so anyone can suggest a change in the same way.

An entry can be removed when the integration is reported as no longer working and nobody responds. Univention can also decline or remove an entry for other reasons.

## Directory structure

All content in this repository is in YAML format. The files are in these directories:

* definitions: the fixed lists that entries refer to, for example capabilities, platforms and integration types
* organizations: the companies or persons who provide integrations
* entries: the catalog entries. Each entry has a subdirectory with one YAML file and optionally logos or images
* tooling: scripts that check or produce the YAML files
* editor: a simple web editor for entries that runs on your own machine. Its README describes how to start it

## License

All files in this repository should contain an SPDX license header. The YAML content is usually licensed under the AGPL. Product icons and images are often protected by trademark rights.
