# Architecture Contract

Use architecture classes consistently:

- **Solution Architecture / HLD** = target technical/solution state and solution-level architecture -> Solution Engineering.
- **Engineering Architecture / LLD / Runtime** = implementation, deployment, detailed technical and actual runtime state -> Engineering.
- **Project Delivery / Work / Dependency / Control Architecture** = delivery decomposition, schedule/dependency/control state -> Project Management & Controls.
- **Experience Architecture** = information, navigation, interaction, state, human task and experience intent -> Product UI/UX.

Product UI/UX may consume Solution constraints, Project delivery context and Engineering feasibility/actual-state evidence. It may return DESIGN IMPACT, REQUIREMENT GAP, SOLUTION IMPACT, PROJECT IMPACT or ENGINEERING IMPACT as bounded interfaces.

Experience Architecture must not be used to specify backend implementation, network/database/cloud topology, code architecture or technical root cause. Conversely, implementation convenience does not automatically override approved experience intent; material divergence requires Design Impact / Design-vs-Actual reconciliation.
