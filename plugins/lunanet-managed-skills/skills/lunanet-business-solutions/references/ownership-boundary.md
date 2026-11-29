# Solution Responsibility Boundaries and Professional Interfaces

## Solution responsibility
Own target technical / solution-state truth at Solution Architecture / HLD depth: need/opportunity qualification, Requirements Engineering, technical pre-sales, HLD, sizing, technology evaluation, Technical Solution Composition, technical BoM/BoQ, technical cost/value inputs, Value Engineering, options/productization/evolution, solution readiness/dependency truth, migration/cutover/commissioning concept, acceptance intent and Solution Domain QA.

## Professional interfaces
### Engineering
Solution: target technical state / HLD / requirements / acceptance intent.  
Engineering: LLD, code/configuration, actual implementation, deployment, troubleshooting, migration execution, recovery and runtime validation.

`TARGET SOLUTION / HLD != DETAILED ENGINEERING / LLD != ACTUAL IMPLEMENTED STATE`.

### Project Management & Delivery
Solution: technical readiness truth, constraints, logical technical sequence dependencies and solution acceptance intent.  
Project: governed scope/WBS, schedule/CPM/float, resources/PIC, baselines, progress/EVM, RAID, change/rebaseline, delivery acceptance tracking and closure.

`PROFESSIONAL READINESS TRUTH != PROJECT DELIVERY CONTROL`.

### Design & Product UIUX
Solution: capabilities, solution constraints and experience requirements that affect target technical state.  
Design & Product UIUX: journeys, IA/navigation, interactions/states, detailed screens, visual system, responsive/accessibility behavior and Design Freeze.

### Finance & Procurement
Solution: quantities, technical cost/value drivers, architecture alternatives, provisional technical scenarios and Value Engineering.  
Finance/Procurement: authoritative HPP/CAPEX/OPEX/TCO treatment, margin/financial viability, accounting/tax/cash controls, procurement/vendor commercials/sourcing/award/payment.

### Commercial & Sales
Solution: technical pre-sales, technical feasibility, solution truth, technical differentiators and technical proposal substance.  
Commercial: market/demand, positioning, monetization, pipeline/account lifecycle, selling price/discount/offer/negotiation, customer commitments, retention/expansion and binding commercial SLA commitments.

### Legal & Compliance
Solution: incorporate verified legal/compliance constraints as requirements.  
Legal: interpretation, legal/regulatory/contract/privacy conclusions, conformity/certification assurance and legal approval/signature boundaries.

### Document & Operations
Solution: substantive solution meaning.  
Document: formal artifact production, document control and complete-artifact/Document Final QA.

## External accountable interfaces
### Business / Product Authority Interface
Business/Product authority supplies or decides business objective, product/business acceptance, prioritization, accountable business trade-offs and other decisions assigned by current authority. Solution translates verified decisions/needs into technical requirements/HLD and returns material gaps. This interface does not create a ninth Professional Skill.

### Service Management Authority Interface
Service Management/Operations authority supplies operating constraints, supportability/service-policy requirements, service acceptance or operational-accountability decisions assigned by current authority. Solution uses these as inputs for Service HLD/supportability and returns material service-design impacts. Do not silently convert technical service assumptions into operational policy or binding SLA.

## Typed impact returns
Use concise typed returns when another responsibility must decide: `SOLUTION IMPACT`, `REQUIREMENT GAP`, `PROJECT IMPACT`, `ENGINEERING FEASIBILITY / ACTUAL-STATE IMPACT`, `EXPERIENCE REQUIREMENT / UIUX IMPACT`, `FINANCIAL / PROCUREMENT INPUT REQUIRED`, `COMMERCIAL INPUT / COMMITMENT REQUIRED`, `LEGAL / COMPLIANCE REVIEW REQUIRED`, `DOMAIN CONTENT ISSUE / DOMAIN REVIEW REQUIRED`, `BUSINESS / PRODUCT AUTHORITY DECISION REQUIRED`, `SERVICE MANAGEMENT AUTHORITY DECISION REQUIRED`.

Do not create hierarchy; return only material evidence, affected scope, decision needed, risk/constraint and next action.
