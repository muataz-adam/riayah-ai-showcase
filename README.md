<p align="center"><img src="assets/riayah-banner.png" alt="Riayah AI — Healthcare AI engineering showcase" width="100%"></p>

# Riayah AI | رعاية

**Independent healthcare AI initiative · Founder & AI Solutions Architect: Muataz Adam Fallatah**

[Project website](https://www.riayah.sa) · [Portfolio case study](https://www.muatazfallatah.sa/en/projects/riayah-ai) · [LinkedIn](https://www.linkedin.com/in/muataz-fallatah)

## Overview

Riayah explores how medical knowledge retrieval, document processing and language models can support access to healthcare information within a unified application. It is designed to support, not replace, clinical judgment.

The website has been deployed; some services have limited availability. Clinical validation has not been established. This repository is a documentation-only engineering showcase, not a runnable medical application or an official clinical service.

## My contribution

As founder and AI solutions architect, I design the application architecture and develop the interface, backend services, AI integrations, medical knowledge retrieval and document processing workflows. My work also includes authentication and role-based access controls.

## Selected implemented capabilities

| Area | Engineering contribution |
| --- | --- |
| Medical knowledge assistance | Document-grounded information retrieval to support generated answers. |
| Medication screening | AI-assisted screening supported by rules and knowledge retrieval. |
| Document processing | Extraction of structured information from medical documents, including laboratory data. |
| Application engineering | Web interface, API services and role-specific access controls. |

These descriptions concern implemented components, not guaranteed clinical performance or current public availability.

## Architecture at a glance

![Conceptual system overview](assets/architecture.svg)

The diagram is a deliberately simplified illustration, not a deployment topology. See [Architecture overview](docs/architecture-overview.md) for the public engineering rationale.

## Technology stack

| Layer | Technologies used |
| --- | --- |
| Interface | React, Vite |
| Backend and data | Python, FastAPI, MongoDB |
| AI | LLM integration, retrieval-augmented generation (RAG) |
| Application security | Authentication, role-based access controls |

## Engineering documentation

- [Project overview and personal contribution](docs/project-overview.md)
- [High-level architecture and design considerations](docs/architecture-overview.md)
- [Capabilities, status and limitations](docs/capabilities-and-limitations.md)
- [Publication and ownership notice](NOTICE.md)

## Intellectual property

Muataz Adam Fallatah is listed as the author and rights holder of two software works associated with RiayahAI registered with the Saudi Authority for Intellectual Property (SAIP).

| Registered work (English rendering) | Registration date |
| --- | --- |
| Riayah AI — Riayah Plus | November 24, 2025 |
| Riayah Plus Medical Artificial Intelligence System | May 6, 2026 |

Both certificates identify the category as computer software and applications. The registrations relate to the deposited versions and do not themselves authorize exploitation, circulation, display or publication, or establish clinical validation or medical regulatory approval. Original certificates and registration identifiers are not published here.

## Publication boundaries

This repository contains selected public-facing documentation and a conceptual diagram only. Proprietary implementation, internal prompts, model routing logic, medical rules, credentials, infrastructure details and private datasets are intentionally excluded. No open-source license is granted here.

## Responsible use

Riayah has not been clinically validated. Do not rely on this showcase for diagnosis, medication decisions or emergency care. No patient data is required or requested by this repository.

---

**MF. — Building Intelligent Systems** · [muatazfallatah.sa](https://www.muatazfallatah.sa)
