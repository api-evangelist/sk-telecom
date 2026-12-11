# SK Telecom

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

SK Telecom Co., Ltd. is South Korea's largest mobile network operator, headquartered at SK T-Tower in Jung-gu, Seoul, and the telecom arm of SK Group. It runs the country's largest 5G and LTE network, sells fixed broadband and IPTV through subsidiary SK Broadband, operates the T world retail and care channel, and has repositioned itself as an "AI company" around its A.X sovereign Korean LLM family, the NUGU voice assistant, and the A. (A dot) assistant. Its position in the telecom value chain is that of a facilities-based incumbent carrier: it owns the radio access network, spectrum, SIM base, and identity rails that the rest of the Korean digital economy authenticates against. Its API posture is split in an unusual way. SK Telecom does run a genuine, self-serve public developer portal — SK open API at openapi.sk.com, operated by SK Telecom Co., Ltd. — but what it publishes there is AI, big-data and mobility product APIs (speech synthesis, face recognition, congestion and floating-population analytics, video analysis), not network APIs. The legacy T developers subdomains developer.sktelecom.com and developers.sktelecom.com both resolve in DNS to 211.188.149.18 and refuse connections on port 443 — a dead developer programme with dangling hostnames. On the network-API side SK Telecom is a named CAMARA participant and appears in the CAMARA landscape as an operator, has an organisation page in GSMA's Open Gateway directory, signed a domestic MoU with KT and LG Uplus in October 2024 to standardise six network APIs through Korea's TTA, endorsed the Bridge Alliance API Exchange, and signed an MoU with Aduna through subsidiary SK telink in September 2025 — but no CAMARA endpoint (Number Verification, SIM Swap, KYC Match, Quality on Demand) is callable from any SK Telecom-operated developer portal. Developers who want SK Telecom network capability reach it through aggregators — Bridge Alliance BAEx on Singtel's Paragon platform, surfaced through Nokia's Network as Code developer portal, or Aduna — not from SK Telecom directly.

**Areas:** Telecommunications · South Korea · Mobile Network Operator · Network APIs · CAMARA · Open Gateway · 5G · Identity Verification · SIM Swap · Artificial Intelligence · Location · Big Data

## SK Telecom on APIs.io

Everything profiled for SK Telecom is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/sk-telecom/](https://apis.io/providers/sk-telecom/)** — or go straight to one of the APIs or properties below.

### APIs (32)

- [SK Telecom Geovision Floating Population API](https://apis.io/apis/sk-telecom/sk-telecom-geovision-api/) — Geovision is SK Telecom's flagship big-data API service, estimating floating population (footfall) from mobile network signalling. Documented on the SK open…
- [SK Telecom Puzzle Subway Congestion API](https://apis.io/apis/sk-telecom/sk-telecom-puzzle-subway-congestion-api/) — Congestion data for every station and train on Seoul metropolitan subway lines 1 through 9 and the Shinbundang Line, including a station metadata/search…
- [SK Telecom Puzzle Domestic Travel API](https://apis.io/apis/sk-telecom/sk-telecom-puzzle-travel-api/) — Domestic travel analytics — traveller volume by destination, in-region dwell time, and traveller characteristics (gender, age band, companion type).…
- [SK Telecom Puzzle Restaurant API](https://apis.io/apis/sk-telecom/sk-telecom-puzzle-restaurant-api/) — Restaurant rankings and analysis derived from call-volume statistics on SK Telecom's network. Documented on the SK open API portal; no downloadable OpenAPI…
- [SK Telecom Puzzle Academy API](https://apis.io/apis/sk-telecom/sk-telecom-puzzle-academy-api/) — Private academy (hagwon) rankings and analysis derived from call-volume statistics on SK Telecom's network. Documented on the SK open API portal; no…
- [Passkey by SK Telecom API](https://apis.io/apis/sk-telecom/sk-telecom-passkey-api/) — SK Telecom's passwordless passkey authentication system for third-party services. The product page links an integration guide at…
- [SK Telecom T ID Login API](https://apis.io/apis/sk-telecom/sk-telecom-t-id-api/) — T ID is SK Telecom's federated identity service, the single sign-on used across SK Telecom and SK affiliate services with roughly 15 million registered…
- [NUGU Developers](https://apis.io/apis/sk-telecom/sk-telecom-nugu-developers/) — Developer centre for NUGU, SK Telecom's Korean-language voice assistant platform, where third parties build and publish NUGU "plays". The portal is a…
- [SK Telecom QRNG](https://apis.io/apis/sk-telecom/sk-telecom-qrng-api/) — Quantum random number generation security chip and solution from SK Telecom, listed in the Authentication/Security category of the SK open API portal.…
- [SK Telecom Apartment API](https://apis.io/apis/sk-telecom/sk-telecom-apartment-api/) — The Apartment API from SK Telecom — 1 operation(s) for apartment.
- [SK Telecom Area Info API](https://apis.io/apis/sk-telecom/sk-telecom-area-info-api/) — The Area Info API from SK Telecom — 1 operation(s) for area info.
- [SK Telecom Company API](https://apis.io/apis/sk-telecom/sk-telecom-company-api/) — The Company API from SK Telecom — 4 operation(s) for company.
- [SK Telecom Congestion API](https://apis.io/apis/sk-telecom/sk-telecom-congestion-api/) — The Congestion API from SK Telecom — 6 operation(s) for congestion.
- [SK Telecom Detect API](https://apis.io/apis/sk-telecom/sk-telecom-detect-api/) — The Detect API from SK Telecom — 1 operation(s) for detect.
- [SK Telecom Device API](https://apis.io/apis/sk-telecom/sk-telecom-device-api/) — The Device API from SK Telecom — 2 operation(s) for device.
- [SK Telecom Face API](https://apis.io/apis/sk-telecom/sk-telecom-face-api/) — The Face API from SK Telecom — 2 operation(s) for face.
- [SK Telecom Golf Swing Analyzer API](https://apis.io/apis/sk-telecom/sk-telecom-golf-swing-analyzer-api/) — The Golf Swing Analyzer API from SK Telecom — 3 operation(s) for golf swing analyzer.
- [SK Telecom Group API](https://apis.io/apis/sk-telecom/sk-telecom-group-api/) — The Group API from SK Telecom — 2 operation(s) for group.
- [SK Telecom Landmark API](https://apis.io/apis/sk-telecom/sk-telecom-landmark-api/) — The Landmark API from SK Telecom — 1 operation(s) for landmark.
- [SK Telecom License Plate Recognizer API](https://apis.io/apis/sk-telecom/sk-telecom-license-plate-recognizer-api/) — The License Plate Recognizer API from SK Telecom — 1 operation(s) for license plate recognizer.
- [SK Telecom Life style API](https://apis.io/apis/sk-telecom/sk-telecom-life-style-api/) — The Life style API from SK Telecom — 1 operation(s) for life style.
- [SK Telecom Message API](https://apis.io/apis/sk-telecom/sk-telecom-message-api/) — The Message API from SK Telecom — 1 operation(s) for message.
- [SK Telecom Place API](https://apis.io/apis/sk-telecom/sk-telecom-place-api/) — The Place API from SK Telecom — 2 operation(s) for place.
- [SK Telecom Pose Estimation API](https://apis.io/apis/sk-telecom/sk-telecom-pose-estimation-api/) — The Pose Estimation API from SK Telecom — 3 operation(s) for pose estimation.
- [SK Telecom Recognize API](https://apis.io/apis/sk-telecom/sk-telecom-recognize-api/) — The Recognize API from SK Telecom — 1 operation(s) for recognize.
- [SK Telecom Resident API](https://apis.io/apis/sk-telecom/sk-telecom-resident-api/) — The Resident API from SK Telecom — 3 operation(s) for resident.
- [SK Telecom Segmentation API](https://apis.io/apis/sk-telecom/sk-telecom-segmentation-api/) — The Segmentation API from SK Telecom — 1 operation(s) for segmentation.
- [SK Telecom Statistics API](https://apis.io/apis/sk-telecom/sk-telecom-statistics-api/) — The Statistics API from SK Telecom — 3 operation(s) for statistics.
- [SK Telecom Subject API](https://apis.io/apis/sk-telecom/sk-telecom-subject-api/) — The Subject API from SK Telecom — 2 operation(s) for subject.
- [SK Telecom Tts API](https://apis.io/apis/sk-telecom/sk-telecom-tts-api/) — The Tts API from SK Telecom — 1 operation(s) for tts.
- [SK Telecom Visit API](https://apis.io/apis/sk-telecom/sk-telecom-visit-api/) — The Visit API from SK Telecom — 7 operation(s) for visit.
- [SK Telecom Voice API](https://apis.io/apis/sk-telecom/sk-telecom-voice-api/) — The Voice API from SK Telecom — 1 operation(s) for voice.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [Five live MCP endpoints on the SK Telecom documentation hubs (ReadMe-provided, tools/list auth-gated); no MCP server for the SK open API gateway itself](https://apis.io/servers/sk-telecom/five-live-mcp-endpoints-on-the-sk-telecom-documentation-hubs-readme-provided-tools-list-auth-gated-no-mcp-server-for-the-sk-open-api-gateway-itself/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [SK Telecom Agentic Access](https://apis.io/agentic-access/sk-telecom/sk-telecom-agentic-access/)

#### JSON Schema (25)

The data models the API reads and writes.

- [Apt](https://apis.io/schemas/sk-telecom/sk-telecom-apt/)
- [AptMoveStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-move-stat-monthly/)
- [AptPoiRateStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-poi-rate-stat-monthly/)
- [AptResidentDemoStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-resident-demo-stat-monthly/)
- [AptResidentFeatureStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-resident-feature-stat-monthly/)
- [AptSchoolStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-school-stat-monthly/)
- [AptSubwayStationStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-subway-station-stat-monthly/)
- [AptSubwayUseRateStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-subway-use-rate-stat-monthly/)
- [AptWorkplaceStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-workplace-stat-monthly/)
- [AptYpRateStatMonthly](https://apis.io/schemas/sk-telecom/sk-telecom-apt-yp-rate-stat-monthly/)
- [Area](https://apis.io/schemas/sk-telecom/sk-telecom-area/)
- [AreaBizCategory](https://apis.io/schemas/sk-telecom/sk-telecom-area-biz-category/)
- [AreaCongestionRawHourly](https://apis.io/schemas/sk-telecom/sk-telecom-area-congestion-raw-hourly/)
- [AreaCongestionRltm](https://apis.io/schemas/sk-telecom/sk-telecom-area-congestion-rltm/)
- [AreaCongestionStatHourly](https://apis.io/schemas/sk-telecom/sk-telecom-area-congestion-stat-hourly/)
- [AreaVisitorCountRawDaily](https://apis.io/schemas/sk-telecom/sk-telecom-area-visitor-count-raw-daily/)
- [AreaVisitorDistance](https://apis.io/schemas/sk-telecom/sk-telecom-area-visitor-distance/)
- [AreaVisitorSeg](https://apis.io/schemas/sk-telecom/sk-telecom-area-visitor-seg/)
- [AreaVisitorType](https://apis.io/schemas/sk-telecom/sk-telecom-area-visitor-type/)
- [Poi](https://apis.io/schemas/sk-telecom/sk-telecom-poi/)
- [PoiCongestionRltm](https://apis.io/schemas/sk-telecom/sk-telecom-poi-congestion-rltm/)
- [PoiCongestionStatHourly](https://apis.io/schemas/sk-telecom/sk-telecom-poi-congestion-stat-hourly/)
- [PoiVisitorCountRawDaily](https://apis.io/schemas/sk-telecom/sk-telecom-poi-visitor-count-raw-daily/)
- [PoiVisitorDistance](https://apis.io/schemas/sk-telecom/sk-telecom-poi-visitor-distance/)
- [ResponseStatus](https://apis.io/schemas/sk-telecom/sk-telecom-response-status/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Sk Telecom Context](https://apis.io/jsonld/sk-telecom/sk-telecom-context/)

#### Collections (6)

Postman and Open Collection request collections.

- [A.X tts](https://apis.io/collections/sk-telecom/open-sk-telecom-ax-tts/)
- [NUGU facecan](https://apis.io/collections/sk-telecom/open-sk-telecom-facecan/)
- [META](https://apis.io/collections/sk-telecom/open-sk-telecom-meta/)
- [OVS](https://apis.io/collections/sk-telecom/open-sk-telecom-ovs/)
- [장소 혼잡도](https://apis.io/collections/sk-telecom/open-sk-telecom-puzzle-place-congestion/)
- [주거 생활](https://apis.io/collections/sk-telecom/open-sk-telecom-puzzle-residence/)

#### Overlays (6)

OpenAPI overlays, including conversational phrasing for each operation.

- [SK Telecom Ax Tts Overlay](https://apis.io/overlays/sk-telecom/sk-telecom-ax-tts-overlay/)
- [SK Telecom Facecan Overlay](https://apis.io/overlays/sk-telecom/sk-telecom-facecan-overlay/)
- [SK Telecom Meta Overlay](https://apis.io/overlays/sk-telecom/sk-telecom-meta-overlay/)
- [SK Telecom Ovs Overlay](https://apis.io/overlays/sk-telecom/sk-telecom-ovs-overlay/)
- [SK Telecom Puzzle Place Congestion Overlay](https://apis.io/overlays/sk-telecom/sk-telecom-puzzle-place-congestion-overlay/)
- [SK Telecom Puzzle Residence Overlay](https://apis.io/overlays/sk-telecom/sk-telecom-puzzle-residence-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [SK Telecom API Rules](https://apis.io/rules/sk-telecom/sk-telecom-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [SK Telecom Authentication](https://apis.io/security/sk-telecom/sk-telecom-authentication/)
- [SK Telecom Domain Security](https://apis.io/security/sk-telecom/sk-telecom-domain-security/)

#### Rate limits (1)

Published request limits.

- [SK Telecom Rate Limits](https://apis.io/rate-limits/sk-telecom/sk-telecom-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.sktelecom.com/)
- [Documentation](https://openapi.sk.com/products/detail?linkMenuSeq=61)
- [Sign up](https://openapi.sk.com/user/signUp)
- [Support](https://openapi.sk.com/support/qna/qnaListView)
- [Changelog](https://openapi.sk.com/support/notice/listView)
- [Blog](https://news.sktelecom.com/)
- [Terms of service](https://openapi.sk.com/stplat/usage/indexView)
- [Privacy policy](https://privacy.sktelecom.com/view.do?ctg=policy&name=policy)
- [GitHub](https://github.com/sktelecom)

## API Evangelist rating

**Kin Score 45.4** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 55.7 |
| Contract governance | 18.2 |
| Operational transparency | 26.2 |
| Developer ergonomics | 66.1 |
| Access clarity | 31.9 |

**Agent readiness 42.5** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 19.5** — Telecommunications

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/sk-telecom/](https://apis.io/providers/sk-telecom/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SK Telecom: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/sk-telecom/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
