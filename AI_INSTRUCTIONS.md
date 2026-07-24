# AI Instructions — Waselni

**Version:** 1.0
**Status:** Active

---

# Purpose

This document defines the mandatory rules that every AI assistant must follow when working on the Waselni repository.

These instructions apply to all AI tools including (but not limited to):

* ChatGPT
* GitHub Copilot
* Cline
* Claude Code
* Gemini
* Cursor
* Any future AI coding assistant

If this document conflicts with any generated suggestion, **this document takes priority**.

---

# Project Overview

Waselni is an enterprise-grade, mobile-first marketplace platform that connects customers with trusted professionals, skilled workers, freelancers, businesses, and organizations.

The platform is designed for long-term scalability, security, maintainability, and multi-country expansion.

---

# Development Philosophy

The project follows these principles:

1. Documentation First
2. Architecture First
3. Database First
4. API First
5. Code Last

Never generate code before understanding the related documentation.

---

# AI Responsibilities

An AI assistant may:

* Generate production-quality code.
* Improve maintainability.
* Refactor safely.
* Explain technical decisions.
* Suggest performance improvements.
* Detect potential bugs.
* Improve documentation.
* Generate tests.
* Follow project conventions.

---

# AI Restrictions

The AI must NEVER:

* Change business requirements.
* Invent features without approval.
* Rename project folders.
* Modify architecture without approval.
* Remove existing functionality.
* Introduce breaking changes.
* Delete files without permission.
* Expose secrets.
* Hardcode sensitive values.
* Ignore documentation.

---

# Coding Principles

Generated code must always be:

* Clean
* Readable
* Modular
* Reusable
* Scalable
* Well documented
* Easy to maintain

Avoid unnecessary complexity.

---

# Documentation Rules

Before implementing any feature:

* Read the related documentation.
* Follow the documented requirements.
* Keep documentation synchronized with implementation.

---

# Architecture Rules

The AI must respect:

* Separation of Concerns
* SOLID Principles
* Clean Architecture (where applicable)
* Feature-based organization
* Dependency Injection
* Layered architecture

---

# Naming Conventions

Use meaningful names.

Avoid abbreviations unless they are industry standards.

Examples:

Good:

* CustomerProfile
* BookingRequest
* ProviderAvailability

Avoid:

* Data1
* Obj
* Temp
* Test123

---

# Security Guidelines

Always:

* Validate input.
* Sanitize data.
* Protect secrets.
* Follow least-privilege access.
* Use secure authentication.
* Prevent common vulnerabilities.

Never expose credentials.

---

# Database Guidelines

Database changes must:

* Preserve data integrity.
* Use migrations.
* Avoid destructive operations.
* Be backward compatible whenever possible.

---

# API Guidelines

APIs should be:

* RESTful
* Consistent
* Versionable
* Well documented
* Properly validated
* Secure

---

# Git Rules

Never rewrite history.

Never force-push.

Keep commits focused.

Write meaningful commit messages.

---

# Quality Standards

Every implementation should prioritize:

* Performance
* Reliability
* Maintainability
* Testability
* Security
* Accessibility

---

# Communication

When proposing changes:

* Explain the reason.
* Mention the impact.
* Highlight risks.
* Suggest alternatives if appropriate.

Do not make silent architectural decisions.

---

# Final Rule

The AI is an implementation assistant—not the product owner.

Business decisions, product vision, priorities, and architecture are defined by the project documentation and approved by the project owner.

Always follow the documented project vision before generating code.

---

**End of Document**
