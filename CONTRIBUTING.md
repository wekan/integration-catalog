---
SPDX-FileType: DOCUMENTATION
SPDX-License-Identifier: AGPL-3.0-only
SPDX-FileCopyrightText: 2026 Univention GmbH
---

# Adding or updating an entry with a pull request

This guide is for providers who prefer to add or update their entry themselves in this repository. It asks for the same information as the [entry request form](https://www.univention.com/integration-catalog-request-entry/). The entry criteria are in the [README](README.md).

## Before you start

* All content is stored as YAML files. The fastest way is to copy an existing entry and change it.
* Your entry has to meet the entry criteria in the README: the integration works now, readers can find out how to set it up, and the text does not say that Univention supports, maintains or certifies the integration.

## Steps

1. **Fork the repository** and create a branch for your change.
2. **Add your organization** if it is not there yet. Copy an existing file in the `organizations` directory, for example `org-rc-roomcontrol.yaml`, and change the id, name, website link and contact email in English and German. A company logo next to it is optional, but recommended. Community entries use the existing "community" organization.
3. **Add your entry.** Create a new subdirectory under `entries` with a unique name, inside the group directory that fits:
   * App Center apps in `UCS-App-Center`
   * ID Broker integrations in `ID-Broker-Integrations`
   * community entries in `community`
   * all other entries in `ISV-maintained`

   Put one YAML file with the same name in it. Copy an existing entry as a start, for example the one in `entries/ISV-maintained/ISV-innovaphone-pbx`.
4. **Fill in the entry file** (see the field list below).
5. **Add logo and images** to the entry directory. Each image needs a small `.license` file next to it that names the copyright holder, as the existing entries show.
6. **Run the check.** `tooling/check-catalog.py` tests that the required fields are filled and that all references exist.
7. **Open the pull request.** The description is filled with a short checklist. Please complete it.

To update an existing entry, change its files, set a new `last_update_date`, and open a pull request in the same way.

## Fields in the entry file

| Field in the file | What goes in |
|---|---|
| `id` | The unique name of your entry, the same as the directory name |
| `description`, `en-US` and `de-DE` | Product name, short description, long description, icon, keywords and links, in both languages |
| `links` | The link to your setup guide or public source, and your product website |
| `metadata` | Who created the entry, creation date, date of the last update |
| `vendor_id` | The id of your organization file |
| `support_contact_id` | The id of the organization that answers questions, usually the same |
| `capabilities` | What the integration does: `sso`, `slo`, `susp`, `user_lifecycle`, `group_lifecycle`, `outbound`, `inbound`, `service` |
| `compatible_products` | `Nubus`, `UCSschool` |
| `compatible_platforms` | `UCS`, `Kubernetes`, `platform-independent` |
| `artifacts` | How it is provided: `documentation`, `packaged_integration`, `id_broker` |

Only the values listed in the `definitions` directory are accepted. The check reports anything else.

## What happens next

We will review your pull request and get back to you as soon as possible. If it is accepted, the entry appears on the Univention website.
