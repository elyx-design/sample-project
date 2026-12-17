# Flows

Flows collect screens on one canvas and connect them into journeys, such as
signing up or moving from a landing page to pricing.

## Guidelines

- Place instances of screens from `design/screens/` rather than rebuilding them.
- Set `draw-connections: .true` on the `file {}` block to show the links
  between screens, as `flow.elyx` does.
- Keep flow-specific annotations and notes here, not in screen files.
- Name each placed screen for its step in the journey.
- Flows sit at the top of the dependency direction: nothing else imports them.

Single screens and their states belong in `design/screens/`.
