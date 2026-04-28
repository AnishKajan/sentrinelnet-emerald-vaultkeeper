# Emerald Vaultkeeper — SentrinelNet

> *Part of the SentrinelNet platform — an agentic security operations blueprint by [Xtrinel](https://xtrinel.com).*

![Hero illustration](../sentrinelnet-frontend/sentrinelnet-frontend/public/icons/emerald-vaultkeeper-sentrinel.svg) <!-- local reference only; asset lives in the sentrinelnet-frontend repo -->

## Role
Emerald Vaultkeeper is the data protection and compliance scanning hero, detecting exposed PII and flagging violations against regulatory frameworks.

## What Emerald Vaultkeeper Does
Emerald Vaultkeeper was the data protection and compliance scanning hero. Emerald Vaultkeeper scanned files, uploads, and data streams for exposed PII (names, SSNs, credentials, API keys) and flagged compliance violations against frameworks like GDPR, HIPAA, and SOC 2. It operated as a pre-commit and runtime guard — developers could integrate it into CI/CD pipelines to catch sensitive data exposure before it reached production.

Vaultkeeper's scanning engine used pattern matching, entropy analysis, and contextual heuristics to distinguish between legitimate data and accidental exposure. It didn't just flag — it classified findings by severity, mapped them to specific compliance requirements, and provided remediation steps so teams could resolve issues without needing a dedicated compliance officer for every alert.

By sitting at both the CI/CD and runtime layers, Emerald Vaultkeeper provided continuous data protection rather than point-in-time audits, ensuring that sensitive data never slipped through development, staging, or production environments undetected.

## Status
This repository represents the architectural blueprint for Emerald Vaultkeeper as originally designed for the SentrinelNet platform. The code has been archived. The SentrinelNet hero system has been carried forward into [Xtrinel](https://xtrinel.com) and its flagship product [VAAST](https://xtrinel.com/vaast).

## SentrinelNet Platform
SentrinelNet was a developer-first agentic security operations platform. Each hero represented a distinct layer of the security workflow:

| Hero | Role |
|------|------|
| Yellow Arbiter | Auth & RBAC gateway |
| Emerald Vaultkeeper | PII detection & compliance scanning |
| Crimson Hunter | Web-facing SAST engine |
| Indigo Overseer | SOAR orchestration |
| Blue Guardian | SIEM (lite & production) |
| Silver Auditor | Document compliance auditing |
| Spectral | CLI orchestrator across all heroes |
| Blaze Enforcer | Browser extension integration layer |