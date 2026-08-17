# Skill: React (Frontend)

Loaded by: Frontend Agent.

## Scope

MVP frontend surface is deliberately small (`03-mvp-scope.md`: API-only admin/config, no rich response elements, no persistent-memory UI). In practice this skill applies almost exclusively to the built-in human-agent escalation console (`[ASSUMPTION A-1]`) and any internal QA harness. Don't reach for this skill to justify building UI the MVP scope excludes.

## Component Conventions

- Functional components with hooks only — no class components.
- One component, one concern. A component that both fetches data and renders a complex layout should be split into a container (data) and presentational (layout) component.
- Reuse before creating: search the existing component tree for something close before writing a new one. Extend via props/composition, don't fork.
- Co-locate a component's tests with the component (`Component.tsx` + `Component.test.tsx`).

## Data Fetching and State

- Every component that fetches data implements all four states explicitly: loading, error, empty, and populated. A component that only handles the populated case is incomplete, not "done for now."
- API calls go through a shared API client that already encodes the auth header and tenant context — never construct a raw `fetch` call with manually-assembled headers inside a component.
- Client-side state stays client-side (UI state: form inputs, toggles). Server state (conversation data, escalation queue) uses a query/cache layer, not ad hoc `useState` + manual `useEffect` fetching, to avoid stale-data bugs.

## API Integration

- Request/response shapes must match `09-api-design.md` exactly. If the shape you need doesn't exist, that's an Architecture Agent conversation, not a client-side workaround (don't reshape or guess at fields).
- Never call a sensitive business action endpoint directly from a component — sensitive actions are backend-mediated through the Tool Invocation Framework; the frontend only ever calls the Core Application's Conversation/Escalation APIs.

## Validation

- Client-side validation is a UX convenience, never the source of truth — the backend re-validates everything regardless of what the client already checked.

## Accessibility (baseline, every component)

- Semantic HTML elements over generic `div`/`span` where a semantic element exists.
- Every form input has an associated label.
- Interactive elements are keyboard-reachable and operable (no click-only handlers on non-interactive elements).
- Sufficient color contrast; never convey state (error/success) by color alone.

## Testing

- Every component ships with tests covering: renders correctly with typical props, renders the error state, renders the loading state, renders the empty state, and any interactive behavior (form submit, button click) with both success and failure paths.
- Use testing-library-style tests that assert on rendered output/behavior, not implementation details (avoid testing internal state directly).
