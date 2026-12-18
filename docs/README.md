# Xeptocore Documentation

Design documents for the project. The main README in the repository root is the best place to start; these documents go deeper.

| Document | Contents |
|---|---|
| [`CONTEXT.md`](CONTEXT.md) | Background, goals, scope, business requirements, and their status |
| [`design/flow-diagram.md`](design/flow-diagram.md) | User flows, the window structure, and the list of screens with their status |
| [`design/design-system.md`](design/design-system.md) | Design tokens, components, icons, and accessibility |
| [`design/technical-design.md`](design/technical-design.md) | Architecture, technology, the detection engine, deployment, sequence and activity diagrams, decisions that changed, and technical debt |
| [`specs/api-contract.md`](specs/api-contract.md) | The REST and WebSocket contract, matching the backend implementation |

## Document status

These documents are synchronised with the code: the backend (`backend/app/main.py`, `detector.py`, `history.py`, `live_session.py`, `scoring.py`, `face_utils.py`) and the frontend (`frontend/src/main`, `frontend/src/renderer`). If a document and the code disagree, **the code is right** and the document needs fixing. Decisions that changed during implementation are recorded in the "Differences from the original plan" section of [`design/technical-design.md`](design/technical-design.md).
