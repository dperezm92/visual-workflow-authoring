# Architecture & contracts

## Canonical authoring model

A workflow graph is a domain document. Visual coordinates and selection state are presentation concerns; node identities, configuration, connections and bindings express business intent.

| Concept | Responsibility |
| --- | --- |
| Workflow | Identity, revision, nodes and edges |
| Node | Stable identity, capability reference and authored configuration |
| Edge | Stable identity, source and target ports, optional transition rule |
| Capability descriptor | Supported operations, configuration schema and typed ports |
| Authoring context | Effective capabilities and constraints for the current workflow |
| Diagnostic | Structured issue, severity, affected element and actionable message |

## Schema-driven configuration

```mermaid
flowchart LR
    A["Operation descriptor"] --> B["Configuration schema"]
    B --> C["Field renderer registry"]
    C --> D["Dynamic property panel"]
    D --> E["Authored configuration"]
    E --> F["Domain validation"]
    F --> G["Diagnostics"]
    G --> D
```

Select field renderers by supported schema and presentation metadata. Operation selection may change required fields, available ports and visibility. Preserve compatible values and explicitly reconcile fields or connections that become invalid.

The frontend can parse and validate basic shape using TypeScript and Zod; business semantics remain backend-owned. Unknown schema versions or unsupported field types must not silently become valid configuration.

## Typed connection lifecycle

```mermaid
sequenceDiagram
    participant U as Author
    participant V as Visual editor
    participant A as Authoring API
    participant D as Domain policy
    U->>V: Connect output to input
    V->>A: Check compatibility with graph revision
    A->>D: Resolve ports and topology
    D-->>A: Eligibility and diagnostics
    A-->>V: Versioned compatibility result
    alt Compatible and current
        V->>A: Persist authored binding
        A->>D: Revalidate before saving
        A-->>V: Updated graph revision
    else Incompatible or stale
        V-->>U: Explain issue and refresh if needed
    end
```

A visual handle is not an independent source of domain truth. Map it to a stable port identity. Connection previews are advisory until the authoritative mutation succeeds.

## Authoring state

Maintain separate state for the persisted graph, local editing intent, remote capability data and transient interaction state. Use semantic request keys and revision checks to discard stale responses. TanStack Query can manage remote state; domain commands remain explicit.

## Publication boundary

Publication validates the whole graph, resolves authored references and creates a versioned executable artifact. An execution engine such as Microsoft Agent Framework consumes that artifact through an adapter. It does not depend on canvas coordinates or UI-specific state.

See [design decisions](design-decisions.md) for trade-offs.
