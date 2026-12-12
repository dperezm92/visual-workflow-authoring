# Patterns & design decisions

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| Canonical domain graph | Independent of the visual graph library | Requires mapping between models |
| Backend-owned descriptors | Consistent operation and port semantics | Requires versioned authoring contracts |
| Schema-driven property panels | Add supported configurations without bespoke screens | Requires a field renderer registry |
| Stable port and edge identities | Preserve connections during safe graph edits | Requires explicit reconciliation rules |
| Authoritative compatibility checks | Prevent unsupported bindings | Requires request lifecycle and stale-result handling |
| Separate preview and publication from execution | Predictable validation and traceability | Adds lifecycle boundaries |

## Graph reconciliation

When configuration changes, compare previous and next effective port identities. Preserve connections whose identities and contracts remain valid. Mark incompatible connections for review, or remove them only through an explicit domain operation. Reordering labels or changing layout must not silently change business semantics.

## Authoring experience

- Render available operations and constraints from the effective authoring context.
- Show validation diagnostics at the affected node, field or edge.
- Distinguish incomplete editing state from publishable state.
- Use typed sample inputs for transition previews; do not confuse false, zero or empty strings with absent values.
- Reject stale writes through revision checks and provide an explicit recovery path.
- Keep undo and redo scoped to authoring commands; define how they interact with persisted revisions.

## Verification

Recommended checks include mapper round trips, schema projection tests, compatibility matrices, graph lifecycle regression tests, stale-response handling and publication parity. Visual rendering tests complement semantic tests rather than replace them.

## Technology references

- [xyflow](https://xyflow.com/)
- [React Flow](https://reactflow.dev/)
- [Vue Flow](https://vueflow.dev/)
- [TanStack Query](https://tanstack.com/query/latest)
- [Zod](https://zod.dev/)
- [n8n](https://docs.n8n.io/)
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)

The design is a generalized reference architecture. It intentionally avoids application-specific code, configuration and deployment claims.
