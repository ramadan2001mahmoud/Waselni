# PROJECT_RULES.md

**Project:** Waselni
**Version:** 1.0
**Status:** Active

---

# Purpose

This document defines the permanent engineering, architecture, documentation, and development rules for the Waselni project.

These rules apply to every contributor, whether human or AI.

---

# Core Principles

Every decision should support one or more of the following:

* Simplicity
* Scalability
* Security
* Maintainability
* Performance
* Reliability
* User Experience

Never sacrifice long-term quality for short-term speed.

---

# Documentation First

No feature may be implemented before its documentation exists.

Every major feature must have:

* Business description
* Functional requirements
* Technical design
* Database impact
* API impact
* Testing requirements

---

# Architecture Rules

The project must follow:

* Modular Architecture
* Separation of Concerns
* SOLID Principles
* Clean Code practices
* Dependency Injection where applicable
* Feature-based organization

Avoid tightly coupled modules.

---

# Folder Structure

Each directory must have a clear responsibility.

* frontend → User interfaces
* backend → APIs and business logic
* database → Schema, migrations, seeds
* docs → Project documentation
* design → UI/UX assets
* tests → Automated testing
* scripts → Utility scripts
* assets → Shared resources

Do not place files in unrelated folders.

---

# Naming Conventions

Use clear and descriptive names.

Examples:

Good

* CustomerProfile
* BookingRequest
* ServiceCategory

Avoid

* temp
* test
* data
* object
* final2

---

# Git Workflow

Use small, focused commits.

Write meaningful commit messages.

Never commit secrets.

Never commit generated build files.

Never force-push to protected branches.

---

# Documentation Standards

Documentation must always be:

* Accurate
* Up to date
* Easy to understand
* Consistent
* Written in English

---

# Security Rules

Always:

* Validate all inputs
* Protect sensitive data
* Apply least-privilege access
* Use secure authentication
* Log security-related events when appropriate

Never expose credentials or API keys.

---

# Database Rules

Database changes must:

* Use migrations
* Preserve data integrity
* Avoid unnecessary duplication
* Support future scalability

Destructive operations require explicit approval.

---

# API Standards

APIs should:

* Follow REST conventions
* Use consistent naming
* Return appropriate HTTP status codes
* Validate requests
* Return structured error responses
* Be version-ready

---

# Code Quality

Every contribution must be:

* Readable
* Modular
* Reusable
* Well documented
* Easy to test

Avoid duplicated logic whenever possible.

---

# Error Handling

Applications should:

* Handle failures gracefully
* Log unexpected errors
* Return meaningful error messages
* Never expose internal implementation details

---

# Testing

Every important feature should include:

* Unit tests
* Integration tests (where applicable)
* Regression testing before release

---

# Performance

Prefer efficient solutions.

Avoid premature optimization.

Measure before optimizing.

---

# Accessibility

User interfaces should be usable by as many people as possible.

Accessibility should be considered from the beginning—not added later.

---

# Decision Making

Whenever multiple solutions exist:

Choose the solution that is:

1. Easier to maintain
2. Easier to understand
3. Easier to scale
4. Better documented

---

# Final Rule

If any implementation conflicts with this document, this document takes precedence until officially updated.

---

**End of Document**
