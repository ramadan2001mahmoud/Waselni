# DECISIONS_LOG

**Project:** Waselni
**Version:** 1.0
**Status:** Active

---

# Purpose

This document records all significant product, business, technical, and architectural decisions made throughout the lifecycle of the Waselni project.

Every important decision must be documented to provide context, preserve rationale, and ensure consistency as the project evolves.

---

# Decision Template

Each decision should follow this structure:

* Decision ID
* Date
* Title
* Category
* Status
* Context
* Decision
* Alternatives Considered
* Consequences
* Owner

---

# Decision-001

**Date:** July 2026

**Title:** Documentation-First Development

**Category:** Engineering

**Status:** Approved

### Context

The project aims to build a scalable, enterprise-grade platform. Beginning implementation without proper documentation increases the risk of inconsistent architecture and unnecessary rework.

### Decision

The project will follow a Documentation-First Development methodology.

Core documentation must be completed and reviewed before implementation begins.

### Alternatives Considered

* Code First
* Prototype First

### Consequences

* Better planning
* Higher consistency
* Easier collaboration
* Reduced technical debt

**Owner:** Project Founder

---

# Decision-002

**Date:** July 2026

**Title:** Mobile-First Strategy

**Category:** Product

**Status:** Approved

### Context

Most target users primarily use smartphones to search for and request services.

### Decision

The first user experience will be designed for mobile devices, with web dashboards supporting administration and provider management.

### Alternatives Considered

* Web First
* Desktop First

### Consequences

* Faster user adoption
* Better accessibility
* Improved customer experience

**Owner:** Project Founder

---

# Decision-003

**Date:** July 2026

**Title:** Hybrid Service Request Model

**Category:** Product

**Status:** Approved

### Context

Different users have different preferences. Some prefer immediate contact, while others prefer a structured booking process.

### Decision

Waselni will support both:

* Direct Contact
* Booking System

Users may choose the interaction method that best fits their needs.

### Alternatives Considered

* Direct Contact Only
* Booking Only

### Consequences

* Greater flexibility
* Better user satisfaction
* Easier future expansion

**Owner:** Project Founder

---

# Decision-004

**Date:** July 2026

**Title:** Documentation Language

**Category:** Documentation

**Status:** Approved

### Context

The project may involve international contributors and AI tools.

### Decision

All project documentation will be written in English.

### Alternatives Considered

* Arabic Only
* Mixed Languages

### Consequences

* Easier collaboration
* Better compatibility with AI tools
* Consistent documentation

**Owner:** Project Founder

---

# Decision-005

**Date:** July 2026

**Title:** Enterprise Project Structure

**Category:** Architecture

**Status:** Approved

### Context

The platform is expected to grow significantly over time.

### Decision

Adopt a modular, enterprise-grade repository structure with clear separation between documentation, backend, frontend, database, testing, deployment, and AI guidance.

### Alternatives Considered

* Minimal structure
* Monolithic repository without documentation organization

### Consequences

* Better scalability
* Easier maintenance
* Improved onboarding for new contributors

**Owner:** Project Founder

---

# Future Decisions

All future approved decisions must be added below using the same template and sequential numbering.

---

**End of Document**
