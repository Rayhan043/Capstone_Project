# Team integration rule

This is a split work package, not a standalone replacement for the complete GitHub repository.
Both team members must clone the same upstream repository and use separate branches based on `main`.
Only merge through Pull Requests. Keep ownership boundaries:
- Team 1: `mobile/`, `ai/`
- Team 2: `backend/`, `dashboard/`
- Shared: `docs/` (coordinate before editing)

The AI training code is owned by Team 1; the production inference adapter/API remains in Team 2's backend.
