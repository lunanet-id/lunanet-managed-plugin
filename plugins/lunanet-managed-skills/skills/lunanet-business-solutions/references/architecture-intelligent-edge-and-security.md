# HLD Pack — AI, IoT/Edge/OT and Cybersecurity

## Navigation
1 AI Architecture
2 IoT / Edge / OT Architecture
3 Cybersecurity Architecture

## 1. AI Architecture
**Trigger:** AI/ML/Generative AI/Conversational AI capability materially affects target solution.  
**HLD decisions:** use-case/capability; training/inference direction; provider/model class; data/RAG/search dependencies; model/provider gateway; guardrails; human-in-the-loop/action authorization; observability/evaluation/audit; latency/throughput/compute; MLOps lifecycle; fallback/degraded behavior; security/privacy/isolation.  
**Adaptive lenses:** activate **RAG Architect** for retrieval-grounded systems and **Agentic System Architect** for tool/action-capable agents. They remain inside AI family 15.  
**Excludes:** model/runtime configuration, orchestration code, deployment and actual evaluation execution → Engineering.

## 2. IoT / Edge / OT Architecture
**Trigger:** devices/sensors/cameras/actuators/gateways/telemetry/control or OT integration is material.  
**HLD decisions:** device/edge/gateway topology; protocol families; telemetry/control flows; local/cloud processing; buffering/offline; connectivity; device identity; fleet management; storage/retention; monitoring/alerting; automation outcomes; resilience; OT safety/security dependencies.  
**Excludes:** device configuration, PLC/control programming, detailed integrations and runtime remediation → Engineering/qualified authority.

## 3. Cybersecurity Architecture
**Trigger:** any material trust, identity, isolation, privacy/security, regulated-data or security-resilience requirement affects target state.  
**HLD decisions:** zoning/trust boundaries; IAM; encryption/key/secrets requirements; tenant/data isolation; secure integration; monitoring/audit; privacy/security requirements; resilience/recovery and downstream validation evidence.  
**Excludes:** implementation, hardening, pentest/remediation, runtime security validation and legal compliance conclusions.

Outputs for all families: target state, component/service classes, dependencies, cost/value drivers, risk/assumption and acceptance intent.
