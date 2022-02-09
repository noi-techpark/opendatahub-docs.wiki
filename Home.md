# Introduction
This wiki is the place for additional information alongside the [Official Open Data Hub Documentation](https://docs.opendatahub.bz.it/en/latest/). It does not in any case replace the official documentation but might contain some more specific information on single datasets, data records, API troubleshooting and FAQs.

[[What is the Open Data Hub?]]  
[[Link set]]

# Domain specific information

## Mobility domain
### [[Additional information on mobility datasets]]
### [Mobility domain FAQ](https://github.com/noi-techpark/odh-docs/wiki/Mobility-domain#mobility-domain)

## Tourism domain
### [[Additional information on tourism datasets]]
### [Tourism domain FAQ](https://github.com/noi-techpark/odh-docs/wiki/Tourism-domain-FAQ)

# Guidelines and Policies for the team to follow

## General Guidelines for new developers
* [[Contributor Guidelines: Getting started]]
* [Contributor Guidelines: Git, GitHub, Pull Requests and merge conflicts](https://docs.opendatahub.bz.it/en/latest/guidelines/contributors.html)

## General Guidelines for the core team
* [[Temporary Docker Servers]] to outsource pipeline development and integration
* [[Internal Quick Start Guide]]: What services/servers do we have to get started as core-team member?
* [[Contributor Guidelines: Kanbans and Issues]]
* Guidelines for AWS Backups and GCP Backups [Detailed Backup Strategy](https://github.com/noi-techpark/gcp-backups/blob/main/docs/noi-backup-asbuilt.adoc)
* [[Domains]]: Guidelines on how to handle domains
* [[Continuous integration]]: CI with Github Actions
* [Flight Rules](https://github.com/noi-techpark/documentation)

## Software Licenses

1. All repositories _have to (mandatory)_ include a license under which the source code is released. By default we release source code in our repositories under the [AGPL-3.0-or-later](https://spdx.org/licenses/AGPL-3.0-or-later.html). 
1. All repositories _should (optional)_ be [REUSE](https://reuse.software/) compliant.

## Content Licenses

1. All repositories _should (optional)_ include licenses for content (like pictures, icons, text other media) under which we or the authors release them. By default we release content in our repositories under the [CC0-1.0](https://spdx.org/licenses/CC0-1.0.html). 

## Trademark Policy

1. All repositories _should (optional)_ contain a trademark.md file, to explain how third parties have to handle contained trademarks. 

## Naming of Web Components

1. All web components html tag names _have to (mandatory)_ start with "odh-". (policy created on April 2nd, 2021)
1. All web components html tag names _have NOT to (mandatory)_ include "webcomp", "widget" or any generic abbreviation. Use the git repo name, which is "webcomp-<functional name>", replacing "webcomp-" through "odh-". (policy created on April 2nd, 2021)
1. All web components titles _have NOT to (mandatory)_ include "Web Component" now "Widget". (policy created on April 2nd, 2021)

## Analytics of web apps

1. All web apps _have to (mandatory)_ include analytics to be able to analyze the use of the tool and plan future investments. (policy created on April 2nd, 2021)