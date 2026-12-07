# Australian Communications and Media Authority

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

The Australian Communications and Media Authority (ACMA) is the Commonwealth regulator for telecommunications, radiocommunications, broadcasting and online content in Australia. It issues carrier licences and apparatus and spectrum licences, maintains the Register of Radiocommunications Licences, administers the Australian telephone numbering plan through the Numbering System, operates the Do Not Call Register, and polices the Telecommunications Consumer Protections and scam-call rules that bind Telstra, Optus, TPG and every other Australian carrier. Its API posture is that of a regulator: two real programmatic surfaces, both attached to a statutory register rather than to a platform. The ACMA Spectrum Licensing API is fully public and anonymous — a WCF service at api.acma.gov.au exposing 22 REST operations (XML and JSON projections of eleven web methods) plus a SOAP endpoint and a live WSDL, letting anyone query licences, licensees, transmitter sites, device registrations, antennas, access areas and the 400 MHz band register, capped at 2,000 records per query. The Do Not Call Register's Real Time Access washing service is a live, publicly-retrievable ColdFusion SOAP WSDL whose three operations require a paid industry subscription, alongside an SFTP automated washing channel at sftp.donotcall.gov.au. ACMA also runs an Azure API Management developer portal at developer.acma.gov.au that is entirely behind a sign-in wall. Public register and licence bulk data is published as daily file downloads and on data.gov.au rather than as a queryable API. ACMA is a regulator, not an operator, so it sits outside the CAMARA and GSMA Open Gateway commitment layer entirely; no CAMARA reference was found anywhere in its public surface.

**Areas:** Telecommunications · Australia · Regulator · Spectrum · Broadcasting · Numbering · Do Not Call Register · Radio Communications · Licensing · Open Data · Government · SOAP

## Australian Communications and Media Authority on APIs.io

Everything profiled for Australian Communications and Media Authority is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/acma/](https://apis.io/providers/acma/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [Do Not Call Register Real Time Access (RTA) Washing Service](https://apis.io/apis/acma/do-not-call-register-washing/) — The Do Not Call Register is operated by the ACMA under the Do Not Call Register Act 2006. Telemarketers and fax marketers must check ("wash") their contact…
- [ACMA Access areas API](https://apis.io/apis/acma/acma-access-areas-api/) — Spectrum licence access areas.
- [ACMA Antennas API](https://apis.io/apis/acma/acma-antennas-api/) — The ACMA antenna register.
- [ACMA Clients API](https://apis.io/apis/acma/acma-clients-api/) — Licensees - the people and organisations that hold licences.
- [ACMA Licence categories API](https://apis.io/apis/acma/acma-licence-categories-api/) — Licence types and the categories beneath them.
- [ACMA Licences API](https://apis.io/apis/acma/acma-licences-api/) — Radiocommunications and 400 MHz band spectrum licence records.
- [ACMA Registrations API](https://apis.io/apis/acma/acma-registrations-api/) — Device registrations and frequency assignments.
- [ACMA Sites API](https://apis.io/apis/acma/acma-sites-api/) — Transmitter sites, including proximity search by latitude/longitude.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (2)

Multi-step workflows that chain operations into a business task.

- [ACMA — organisation spectrum footprint](https://apis.io/arazzos/acma/acma-organisation-spectrum-footprint/)
- [ACMA — spectrum survey by location](https://apis.io/arazzos/acma/acma-spectrum-survey-by-location/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [acma-spectrum-licensing](https://apis.io/servers/acma/acma-spectrum-licensing/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Australian Communications and Media Authority Agentic Access](https://apis.io/agentic-access/acma/acma-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [AccessAreaResponse](https://apis.io/schemas/acma/acma-access-area-response/)
- [AntennaSearchResponse](https://apis.io/schemas/acma/acma-antenna-search-response/)
- [AssignmentRangeResponse](https://apis.io/schemas/acma/acma-assignment-range-response/)
- [CategoryListResponse](https://apis.io/schemas/acma/acma-category-list-response/)
- [ClientSearchResponse](https://apis.io/schemas/acma/acma-client-search-response/)
- [FourHundredMHzSearchResponse](https://apis.io/schemas/acma/acma-four-hundred-mhz-search-response/)
- [LicenceListResponse](https://apis.io/schemas/acma/acma-licence-list-response/)
- [LicenceSearchResponse](https://apis.io/schemas/acma/acma-licence-search-response/)
- [RegistrationSearchResponse](https://apis.io/schemas/acma/acma-registration-search-response/)
- [SiteByLocationResponse](https://apis.io/schemas/acma/acma-site-by-location-response/)
- [SiteSearchResponse](https://apis.io/schemas/acma/acma-site-search-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Acma Context](https://apis.io/jsonld/acma/acma-context/)

#### Examples (11)

Example requests and responses.

- [Australian Communications and Media Authority 400Mhz Register Search](https://apis.io/examples/acma/acma-400mhz-register-search/)
- [Australian Communications and Media Authority Access Area](https://apis.io/examples/acma/acma-access-area/)
- [Australian Communications and Media Authority Antenna Search](https://apis.io/examples/acma/acma-antenna-search/)
- [Australian Communications and Media Authority Assignment Range](https://apis.io/examples/acma/acma-assignment-range/)
- [Australian Communications and Media Authority Category List](https://apis.io/examples/acma/acma-category-list/)
- [Australian Communications and Media Authority Client Search](https://apis.io/examples/acma/acma-client-search/)
- [Australian Communications and Media Authority Licence List](https://apis.io/examples/acma/acma-licence-list/)
- [Australian Communications and Media Authority Licence Search](https://apis.io/examples/acma/acma-licence-search/)
- [Australian Communications and Media Authority Registration Search](https://apis.io/examples/acma/acma-registration-search/)
- [Australian Communications and Media Authority Site By Location](https://apis.io/examples/acma/acma-site-by-location/)
- [Australian Communications and Media Authority Site Search](https://apis.io/examples/acma/acma-site-search/)

#### Collections (1)

Postman and Open Collection request collections.

- [ACMA Spectrum Licensing API](https://apis.io/collections/acma/open-acma-spectrum-licensing/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Australian Communications and Media Authority Spectrum Licensing Overlay](https://apis.io/overlays/acma/acma-spectrum-licensing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Australian Communications and Media Authority API Rules](https://apis.io/rules/acma/acma-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Australian Communications and Media Authority Authentication](https://apis.io/security/acma/acma-authentication/)
- [Australian Communications and Media Authority Domain Security](https://apis.io/security/acma/acma-domain-security/)
- [Australian Communications and Media Authority Vulnerability Disclosure](https://apis.io/security/acma/acma-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Australian Communications and Media Authority Plans](https://apis.io/plans/acma/acma-plans/)
- [Australian Communications and Media Authority Price Estimates](https://apis.io/plans/acma/acma-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Australian Communications and Media Authority Rate Limits](https://apis.io/rate-limits/acma/acma-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Australian Communications and Media Authority Finops](https://apis.io/finops/acma/acma-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.acma.gov.au/)
- [Documentation](https://www.acma.gov.au/radiocomms-licence-data)
- [Getting started](https://www.acma.gov.au/register-radiocommunication-licences-rrl)
- [API reference](https://www.acma.gov.au/sites/default/files/2019-11/Spectrum%20licensing%20API.docx)
- [Pricing](https://www.donotcall.gov.au/industry/subscription-overview)
- [Sign up](https://www.donotcall.gov.au/industry/create-account)
- [Support](https://www.acma.gov.au/contact-us)
- [Security](https://www.acma.gov.au/vulnerability-disclosure-policy)
- [Terms of service](https://www.acma.gov.au/radiocomms-licence-data#terms-and-conditions)
- [Privacy policy](https://www.acma.gov.au/privacy-policy)

## API Evangelist rating

**Kin Score 47.9** — developing · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 52.3 |
| Contract governance | 4.5 |
| Operational transparency | 36.8 |
| Developer ergonomics | 35.1 |
| Access clarity | 65.8 |

**Agent readiness 34.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |

**Regulatory alignment 26.5** — Government & Public Sector

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/acma/](https://apis.io/providers/acma/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Australian Communications and Media Authority: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/acma/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
