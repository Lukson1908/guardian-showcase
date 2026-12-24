# Guardian — AI Code Protection & Security Framework

## Project Overview

Guardian is an ongoing independent cybersecurity and software quality project designed to improve the safety, reliability and integrity of AI-assisted software development.

The project addresses risks associated with AI-generated code through automated security controls, engineering standards and structured verification processes.

## Key Security Areas

- Application security and secure software development
- AI-generated code validation
- Static code analysis
- Vulnerability and dependency scanning
- Regression prevention
- Software supply chain security
- CI/CD security and quality gates
- Code integrity and approval controls
- N+1 detection and resource efficiency
- Automated testing and security monitoring

## Conceptual Security Workflow

```mermaid
flowchart TD
    A[Approved requirement] --> B[Risk assessment and plan]
    B --> C[AI-assisted implementation]
    C --> D{Guardian checks on changed code}
    D -->|Block: evidence of a defect| C
    D -->|Review required: cannot be proven safe| E[Independent semantic review]
    D -->|Pass| F[CI: tests, static analysis, dependency audit]
    E -->|Fail| C
    E -->|Pass| F
    F -->|Fail| C
    F -->|Pass| G{Owner approval}
    G -->|Rejected| C
    G -->|Approved| H[Merge and deployment]
    H --> I[Production verification and evidence record]
    I -.->|Lessons and new regression tests| B
```

This diagram illustrates the intended control flow at a high level, not the complete internal implementation. Full technical enforcement of every step is not yet established.

## Technologies and Tools

- GitHub and GitHub Actions
- TypeScript and Node.js
- SonarCloud
- Semgrep
- Sentry
- Vitest
- Playwright
- Graphify

## My Role — Founder, System Designer & Project Owner

Guardian originated entirely from my own vision, ideas and security concepts.

I am responsible for the project's overall strategy, system design, security requirements, protection mechanisms, engineering standards and development direction.

I use AI-assisted development tools primarily for code implementation and technical assistance, while retaining ownership of the original concepts, design decisions, requirements and final approvals.

My responsibilities include:

- Developing original security and code protection concepts.
- Designing system architecture and protection mechanisms.
- Defining security and engineering standards.
- Identifying risks and developing preventive strategies.
- Directing and coordinating AI-assisted implementation.
- Reviewing technical evidence and validation results.
- Overseeing quality assurance and production readiness.

Guardian represents my ability to transform original ideas into practical technical solutions by combining cybersecurity principles, systems thinking and AI-assisted software development.

## Project Objectives

- Reduce security risks associated with AI-generated code.
- Prevent unsafe or unverified changes from reaching production.
- Improve software reliability and maintainability.
- Establish repeatable security validation processes.
- Balance security, performance and operational efficiency.

## Experimental Evidence

[Experiment 01 — Comparative code-review benchmark (18 December 2026)](https://github.com/Lukson1908/cybersecurity_portfolio/blob/main/projects/guardian-benchmarks.md#experiment-01--comparative-code-review-benchmark) records a controlled synthetic comparison, with a CONDITIONAL GO outcome and explicit limitations.

[Guardian 2.3.0 release test (23 December 2026)](https://github.com/Lukson1908/cybersecurity_portfolio/blob/main/projects/guardian-benchmarks.md#23-december-2026--guardian-230-release-test) compares the new version with the previous one on unseen synthetic data. It identified more defects but failed two acceptance criteria, and was released under a documented owner exception. Further experiments are planned. Detailed engineering evidence remains private.

## Project Status

Active development and use within a private software environment. Current release: Guardian 2.3.0 (23 December 2026).

## Confidentiality

This case study provides a high-level overview of the project. Proprietary source code, internal security configurations and confidential operational information are not publicly disclosed.

## Professional Portfolio

- [Cybersecurity Portfolio](https://github.com/Lukson1908/cybersecurity_portfolio)
- [LinkedIn — Lukas Aleksandrowicz](https://www.linkedin.com/in/lukas-aleksandrowicz-a44388164)

This repository is a public project showcase, not a distribution of Guardian's private implementation. No production-readiness or independent certification claim is made.
