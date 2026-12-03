# BMAD-inspired working instructions

Use this lightweight workflow to keep the project specification ahead of the
implementation. It does not install or replace the BMAD framework.

1. **Analyze:** Define the problem, users, assumptions, and constraints in
   [`project/spec.md`](../project/spec.md). Capture supporting sources in
   [`knowledge/`](../knowledge/).
2. **Plan:** Turn the goal into identified requirements and observable acceptance
   criteria. Resolve or record open questions before committing to a solution.
3. **Design:** Document the approach, integrations, and decisions in the
   specification. Record prerequisites and non-sensitive setup in
   [`environment/`](../environment/).
4. **Implement:** Break the approved scope into tasks linked to requirements.
   Update the specification when decisions or scope change.
5. **Verify:** Check each acceptance criterion, including failure cases, and
   record results and outstanding issues alongside the project specification.

When using an AI agent, provide the relevant specification and references,
ask it to identify assumptions, and review its changes and verification results.
