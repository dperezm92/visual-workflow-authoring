# Visual Workflow Authoring

**A declarative architecture for visual workflow editors, typed configuration and governed graph design.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vue](https://img.shields.io/badge/Vue.js-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D)
![xyflow](https://img.shields.io/badge/xyflow-334155?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

## Overview

A reference design for building visual workflow editors that configure business operations, AI agents and automation without embedding execution semantics in the user interface.

The architecture combines graph-based authoring, declarative capability descriptors, schema-driven forms and backend-owned validation. The visual editor is a projection of the canonical workflow model, not an execution engine.

> Documentation-only engineering case study. The design generalizes practical authoring patterns and does not claim to be a deployable product.

## Architecture

```mermaid
flowchart TD
    C["Capability catalog"] --> A["Authoring context"]
    A --> V["Visual graph editor"]
    A --> F["Schema-driven configuration panel"]
    V --> U["Authoring commands"]
    F --> U
    U --> M["Canonical workflow model"]
    M --> V
    M --> G["Backend validation & compatibility"]
    G --> D["Structured diagnostics"]
    D --> V
    D --> F
    M --> P["Publication service"]
    P --> Q["Publication validation & normalization"]
    G -. Shared validation rules .-> Q
    Q -->|Valid| R["Versioned execution manifest"]
    Q -->|Invalid| D
    R --> E["Execution engine"]
```

| Layer | Responsibility |
| --- | --- |
| Visual authoring | Render nodes, connections, selection and editing interactions. |
| Authoring context | Expose capabilities, configuration schemas, ports and supported operations. |
| Domain model | Represent workflow intent, node identity, bindings and transitions. |
| Configuration panel | Project declarative schemas into editable forms. |
| Governance | Validate topology, compatibility, required configuration and business rules. |
| Publication | Produce a validated execution artifact for the selected engine. |

## Engineering focus

- **Canonical graph:** separate domain identifiers and authored configuration from presentation state.
- **Capability-driven authoring:** derive available operations and input/output contracts from a governed catalog.
- **Schema-to-Form:** generate configuration panels using schema metadata and reusable field renderers.
- **Typed connections:** check source and target contracts instead of relying on visual connector proximity.
- **Graph lifecycle:** preserve identifiers and reconcile edges when dynamic ports change.
- **Consistent validation:** share authoritative rules across editing, preview and publication.

## Technology positioning

| Technology | Role |
| --- | --- |
| TypeScript | Typed frontend contracts, domain projections and authoring commands. |
| React / Vue | Component-based interfaces and configuration panels. |
| xyflow | Reference for node-based graph rendering and interactions. |
| TanStack Query | Remote authoring context, request lifecycle and cache management. |
| Zod | Client-side boundary parsing and form validation. |
| Ant Design / PrimeVue | Reusable UI components and configuration controls. |
| C# / .NET | Domain services, descriptor resolution and authoritative validation. |
| n8n | Reference for declarative node configuration, operation catalogs and workflow authoring patterns. |

These are architectural choices and reference technologies, not mandatory dependencies. Client-side schema validation complements, but does not replace, server-side policy enforcement.

## Example use case

An author adds an AI classification node and connects its structured output to a conditional routing node. The configuration panel displays valid output fields and operators from the authoring context. The backend verifies compatibility and previews the transition using sample data. When publication succeeds, the normalized workflow is sealed into an execution artifact.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture & contracts](docs/architecture.md) | Canonical graph, capability descriptors, dynamic forms and compatibility. |
| [Patterns & design decisions](docs/design-decisions.md) | Identity, graph reconciliation, state management, validation and trade-offs. |

## Related portfolio studies

[Browse the engineering knowledge base and related architecture studies](https://github.com/dperezm92/agentic-engineering-knowledge-base).

---

*Full Stack Engineering · Visual Authoring · Declarative Configuration · Workflow Architecture*
