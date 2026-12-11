# Architecture overview

[Back to showcase](../README.md)

![Conceptual architecture](../assets/architecture.svg)

## Public abstraction

The application combines a React web interface with Python/FastAPI application services, AI-assisted workflows and data services. The diagram groups responsibilities for explanation; it does not disclose service topology, endpoint names, internal schemas, routing policies or security configurations.

| Responsibility | Engineering rationale |
| --- | --- |
| Interface | Provide a consistent interaction layer for application workflows. |
| Application services | Coordinate application logic and access-controlled operations. |
| AI assistance | Combine language models with document retrieval and processing rather than relying on generated text alone. |
| Data services | Support application persistence and knowledge access. |

## Design considerations

The design separates application responsibilities from AI-assisted processing and uses role-based access controls for role-specific operations. These are implementation characteristics, not claims of complete security. Clinical judgment remains outside the authority of the application.

## Disclosure boundary

No original source code, internal model configuration, algorithms, prompts, clinical rules, credentials or deployment details are supplied. The conceptual diagram should not be interpreted as a complete technical specification.
