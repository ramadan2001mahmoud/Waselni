# 1. Introduction

## 1.1 Purpose

This document serves as the master Software Architecture Document (SAD) for the Waselni platform. It defines the architectural foundation, system components, design decisions, and technical strategies that guide the development of the platform. This document is the authoritative technical blueprint for all engineering activities and ensures that the system is built with a consistent, scalable, and maintainable architecture from the outset.

## 1.2 System Overview

Waselni is a mobile-first digital marketplace that connects customers with trusted service providers across a wide range of professional, technical, skilled, and business services. The platform enables users to discover, compare, contact, and book service providers while giving providers tools to manage their profiles, services, availability, bookings, and customer relationships.

The system supports multiple user roles including Customers, Individual Service Providers, Companies, Moderators, Administrators, and Super Administrators. Each role has clearly defined permissions enforced through Role-Based Access Control (RBAC).

## 1.3 Architecture Scope

This architecture document covers the following aspects of the Waselni platform:

* Mobile application.
* Admin dashboard.
* Backend services.
* Database.
* APIs.
* Authentication.
* Infrastructure.
* Security.
* Scalability.

## 1.4 Intended Audience

This document is intended for the following readers:

* Software engineers.
* Backend developers.
* Mobile developers.
* Frontend developers.
* DevOps engineers.
* Technical stakeholders.

## 1.5 Relationship With Other Documents

This System Architecture document is part of a broader documentation framework and relates to the following documents:

* **Product Requirements Document (PRD):** Defines the functional and non-functional requirements that the architecture must satisfy.
* **Architecture Decision Records (ADRs):** Record specific architectural decisions and their rationale. All ADRs referenced in this document are maintained in `docs/architecture/ARCHITECTURE_DECISIONS.md`.
* **Database Design:** Defines the data model, schema, and relationships derived from the architecture.
* **API Design:** Defines the API contracts and endpoints based on the architectural decisions.
* **Development Documentation:** Provides implementation guidelines that follow the architectural patterns defined here.

# 2. Architecture Goals

## 2.1 Overview

Architecture goals define the quality attributes and design priorities that guide every technical decision made for the Waselni platform. These goals ensure that the architecture consistently supports business objectives, user expectations, and long-term platform evolution. Each goal is derived from the functional and non-functional requirements documented in the Product Requirements Document and aligned with the decisions recorded in the Architecture Decision Records.

## 2.2 Scalability Goal

The architecture must support the platform's growth trajectory without requiring fundamental redesign. The modular monolith approach combined with Clean Architecture ensures that as the user base, provider network, and booking volume increase, the system can scale vertically during the MVP phase and transition to horizontal scaling when needed.

Specific scalability objectives include:

* Supporting thousands of concurrent users during normal operation.
* Accommodating hundreds of thousands of registered users.
* Enabling hundreds of thousands of service providers.
* Managing millions of bookings over time.
* Supporting expansion into new cities, regions, and countries.
* Allowing future migration to a distributed microservices architecture without rewriting the core business logic.

## 2.3 Maintainability Goal

The architecture must ensure that the codebase remains clean, well-organized, and easy to modify as the platform evolves. Clean Architecture enforces separation of concerns by dividing the system into distinct layers: presentation, application, domain, and infrastructure. This separation ensures that changes in one layer do not ripple through the entire system.

Specific maintainability objectives include:

* Clear separation of business logic from framework and infrastructure code.
* Independent modules with well-defined boundaries and responsibilities.
* Easy addition of new features without modifying existing core logic.
* Reduced technical debt through consistent architectural patterns.
* Code that is self-documenting and easy for new developers to understand.

## 2.4 Performance Goal

The architecture must deliver a fast and responsive user experience on mobile devices and web dashboards. Performance considerations are embedded in every architectural layer, from database query design to API response optimization.

Specific performance objectives include:

* API average response time under 500 ms under normal load.
* Search results displayed within 2 seconds.
* Mobile application startup within 3 seconds on supported devices.
* Efficient database queries with proper indexing and pagination.
* Optimized API communication minimizing payload size and round trips.
* Smooth mobile experience with minimal loading states.

## 2.5 Security Goal

The architecture must enforce security at every layer of the system. Authentication, authorization, data protection, and auditability are foundational requirements that influence the design of APIs, database access, file storage, and infrastructure.

Specific security objectives include:

* Secure authentication using JWT access tokens and refresh tokens.
* Role-Based Access Control (RBAC) enforced on every protected API endpoint.
* Data protection through encryption in transit and at rest.
* Secure API access with rate limiting, input validation, and abuse detection.
* Comprehensive audit logging for all privileged operations.
* Multi-Factor Authentication (MFA) support for administrative accounts.

## 2.6 Reliability Goal

The architecture must ensure that the platform remains available and operational even in the presence of failures. Reliability is achieved through careful error handling, automated recovery procedures, and robust data management.

Specific reliability objectives include:

* Target system availability of 99.9% or higher.
* Graceful error handling with meaningful user feedback.
* Automated retry mechanisms for temporary failures.
* Regular automated backups with defined recovery procedures.
* Disaster recovery capability to restore service within acceptable timeframes.
* Health monitoring for all critical services.

## 2.7 Developer Experience Goal

The architecture must support a productive and consistent development workflow. Clear project structure, comprehensive documentation, and automated pipelines reduce friction and enable the team to deliver features efficiently.

Specific developer experience objectives include:

* Clear and consistent project structure that follows Clean Architecture conventions.
* Comprehensive architecture documentation including this SAD and the ADRs.
* Consistent development workflow enforced through tooling and guidelines.
* Automated testing at unit, integration, and end-to-end levels.
* Automated CI/CD pipelines using GitHub Actions.
* Containerized development environment using Docker.

## 2.8 Architecture Success Criteria

The architecture will be considered successful when the following measurable outcomes are achieved:

* The MVP is delivered on time, within scope, and with the defined quality attributes.
* New features can be added to the platform without modifying existing core business logic.
* API response times remain within defined targets under normal load.
* Security audits pass without critical findings.
* System availability meets the 99.9% target.
* The codebase remains modular and maintainable after 12 months of active development.
* Development onboarding time for new engineers is minimized due to clear architecture and documentation.
* The platform demonstrates the ability to scale and evolve without requiring a complete rewrite.

# 3. Architectural Principles

## 3.1 Overview

Architectural principles define the fundamental rules and constraints that guide every design decision made for the Waselni platform. These principles ensure consistency across the system, prevent architectural drift, and provide a clear framework for evaluating trade-offs. Every engineer working on the platform is expected to understand and follow these principles. Deviations require documented justification and architectural review.

## 3.2 Clean Architecture Principle

The system shall follow Clean Architecture to enforce separation of concerns and maintain independence between business logic, application workflows, infrastructure, and presentation layers.

Key commitments include:

* Business logic must be independent of frameworks, databases, and external services.
* The domain layer shall contain all core business rules and entities with zero external dependencies.
* The application layer shall define use cases that orchestrate domain logic without depending on infrastructure details.
* The infrastructure layer shall implement interfaces defined by inner layers, never the reverse.
* Dependency inversion shall be enforced: outer layers depend on inner layers, not the opposite.
* This structure ensures that business rules remain testable, maintainable, and replaceable without affecting the core domain.

## 3.3 Modular Design Principle

The system shall be organized into feature-based modules with clear responsibilities, low coupling, and high cohesion. This modular structure prepares the platform for future extraction into microservices when scaling demands it.

Key commitments include:

* Each module shall own a specific business domain (e.g., User Management, Booking, Service Catalog).
* Modules shall communicate through well-defined interfaces and application-level use cases.
* Cross-module dependencies shall be minimized and explicitly documented.
* Modules shall be independently testable.
* The modular boundaries defined today shall serve as the extraction boundaries for future microservices.
* No module shall directly access another module's database or internal state.

## 3.4 API First Principle

All backend capabilities shall be exposed through well-defined APIs. The API is the contract between the backend and all client applications, ensuring frontend and backend teams can work independently.

Key commitments include:

* RESTful API design with consistent resource naming, HTTP methods, and status codes.
* Clear API contracts defined and documented before implementation.
* API versioning shall be used when breaking changes are unavoidable.
* Client applications shall communicate with the backend exclusively through the API.
* The API shall be designed with future third-party integrations in mind.
* API documentation shall be maintained alongside the implementation.

## 3.5 Security by Design Principle

Security shall be considered from the earliest stages of design, not added as an afterthought. Every architectural decision must account for authentication, authorization, data protection, and auditability.

Key commitments include:

* Authentication is required for all protected resources.
* Authorization (RBAC) shall be enforced on every protected API endpoint.
* Sensitive data shall be encrypted in transit and at rest.
* Input validation shall be performed on both client and server sides.
* Security logging shall capture authentication events, authorization failures, and privileged operations.
* Security reviews shall be conducted before major releases.
* The principle of least privilege shall guide all permission assignments.

## 3.6 Scalability by Design Principle

The architecture shall be prepared for growth from day one. While the MVP uses a modular monolith, all design decisions shall support future horizontal scaling and service decomposition.

Key commitments include:

* Backend services shall be stateless where possible to enable horizontal scaling.
* Database queries shall be optimized with proper indexing, pagination, and query planning.
* Caching strategies shall be considered for frequently accessed data.
* Background processing shall be used for non-real-time operations.
* The modular monolith structure shall allow individual modules to be extracted into independent services.
* Database design shall support future read replicas, partitioning, and sharding.

## 3.7 Documentation First Principle

Important architectural and technical decisions must be documented before or during implementation, not after. Documentation is treated as a first-class deliverable alongside code.

Key commitments include:

* All significant architectural decisions shall be recorded as Architecture Decision Records (ADRs).
* Documentation shall be maintained in the repository alongside the code it describes.
* Documentation updates shall be included in the same pull request as the related code changes.
* The System Architecture Document (SAD) shall be updated when architectural changes occur.
* API documentation shall be generated or maintained as part of the development workflow.
* Clear documentation reduces onboarding time and prevents knowledge silos.

## 3.8 Quality and Testing Principle

Quality is built into the development process through automated testing, code review, and continuous improvement practices. Every feature must be testable at multiple levels.

Key commitments include:

* Unit tests shall cover domain logic and business rules.
* Integration tests shall verify interactions between modules and external services.
* End-to-end tests shall validate critical user journeys.
* Code review is required for all pull requests.
* Automated quality gates shall be enforced in the CI/CD pipeline.
* Test coverage shall be monitored and maintained at defined thresholds.
* Performance testing shall be conducted before major releases.

## 3.9 Backward Compatibility Principle

Changes to the system shall avoid breaking existing functionality. When breaking changes are unavoidable, they must be carefully managed through versioning and migration strategies.

Key commitments include:

* API changes shall be backward compatible whenever possible.
* When breaking API changes are required, a new API version shall be introduced while maintaining the previous version for a defined migration period.
* Database migrations shall be designed to be reversible and non-destructive.
* Deprecated features shall be communicated clearly with a defined removal timeline.
* Client applications shall be given adequate notice before breaking changes take effect.

## 3.10 Architecture Governance Principle

Architecture decisions shall be reviewed, recorded, and governed to maintain consistency across the system as it evolves.

Key commitments include:

* Significant architecture changes require review by the technical lead or architecture team.
* All major decisions shall be recorded as ADRs with clear rationale and consequences.
* Architecture consistency shall be enforced through code reviews and automated checks.
* Deviations from established architectural principles shall be documented and justified.
* Regular architecture reviews shall be conducted to identify technical debt and improvement opportunities.
* The architecture shall evolve through deliberate decisions, not accidental complexity.

# 4. System Context

## 4.1 Overview

The System Context view defines the boundary of the Waselni platform and its interactions with external actors and systems. This is the highest-level view in the C4 Model and establishes a shared understanding of what the platform does, who interacts with it, and which external dependencies it relies on. The context boundary separates capabilities that the platform owns and controls from those provided by external systems and actors.

## 4.2 System Boundary

The Waselni platform is a mobile-first digital marketplace that owns and manages the following capabilities within its boundary:

* **User Management:** Registration, authentication, profile management, role assignment, and account lifecycle.
* **Service Marketplace:** Provider profiles, service listings, categories, subcategories, and pricing.
* **Service Discovery:** Search, filtering, sorting, and provider comparison.
* **Booking Management:** Booking requests, acceptance, rejection, rescheduling, cancellation, and status tracking.
* **Communication:** In-app messaging between customers and providers.
* **Reviews and Ratings:** Submission, moderation, and display of customer feedback.
* **Notifications:** In-app notifications, email notifications, and push notification readiness.
* **Administration:** User management, provider verification, content moderation, platform configuration, and analytics.

The platform boundary excludes online payments, third-party identity verification, and external mapping services, which are handled by external systems.

## 4.3 External Actors

### Customer

The customer is the primary end-user of the platform, seeking professional services from verified providers.

Key responsibilities:

* Create and manage a personal account.
* Browse service categories and search for providers.
* View provider profiles, ratings, and reviews.
* Create booking requests.
* Communicate with providers through in-app messaging.
* Submit ratings and reviews after completed services.
* Report inappropriate content or behavior.

### Individual Service Provider

The Individual Service Provider is a verified professional offering services through the platform.

Key responsibilities:

* Create and manage a professional profile.
* Publish, update, and manage services.
* Accept or reject booking requests.
* Communicate with customers.
* Manage availability and service areas.
* Maintain accurate service information.

### Company

The Company is a registered business entity that provides services and may manage multiple staff members.

Key responsibilities:

* Create and manage a company profile.
* Publish and manage company services.
* Handle customer booking requests.
* Communicate with customers.
* Manage team members (future capability).
* Monitor team performance (future capability).

### Moderator

The Moderator is responsible for maintaining platform quality and enforcing community guidelines.

Key responsibilities:

* Review reported content and user behavior.
* Moderate reviews, messages, and service listings.
* Suspend accounts or services that violate platform policies.
* Escalate serious violations to administrators.

### Administrator

The Administrator manages platform operations, user accounts, and system configuration.

Key responsibilities:

* Manage user accounts and provider verification.
* Manage service categories and platform settings.
* Monitor platform activity and analytics.
* Handle escalated moderation cases.
* Configure system-wide notifications and announcements.

## 4.4 External Systems

The Waselni platform interacts with the following external systems. Specific vendor selections are documented in the Architecture Decision Records.

### Payment Providers (Future)

Online payment processing will be integrated in a future phase. The architecture must support integration with one or more payment gateways for processing customer-to-provider payments, refunds, and commission handling.

### Maps and Location Services

Location-based features such as provider search by city, service area configuration, and distance-based sorting require integration with mapping and geolocation services.

### Email Service

Transactional emails including account verification, password reset, booking confirmations, and administrative notifications are delivered through an external email service provider.

### SMS Service

Phone number verification and optional notification delivery require integration with an SMS service provider.

### Push Notification Service

Mobile push notifications for booking updates, messages, and reminders are delivered through platform-specific push notification services.

### File Storage Service

User-uploaded content including profile photos, service images, portfolio files, and verification documents are stored in an external file storage service.

## 4.5 System Context Diagram Description

The C4 System Context Diagram for the Waselni platform is described as follows:

At the center of the diagram is the **Waselni Platform** — the software system being built. Surrounding the platform are the five user roles described above: **Customer**, **Individual Service Provider**, **Company**, **Moderator**, and **Administrator**. Each role interacts with the platform through its respective client application (mobile app or web dashboard).

Surrounding the external perimeter are the external systems: **Email Service**, **SMS Service**, **Push Notification Service**, **File Storage Service**, and **Maps and Location Services**. A future **Payment Provider** is shown with a dashed boundary indicating planned integration.

Arrows flow from users into the platform representing actions such as searching, booking, and communicating. Arrows flow from the platform to external systems representing outbound calls for email delivery, file storage, and location data.

## 4.6 System Context Summary

The Waselni platform operates as the central system within a well-defined boundary, serving five distinct user roles and depending on five external systems for non-core capabilities.

* **System Responsibility:** Connect customers with trusted service providers through a mobile-first marketplace, managing the full lifecycle from discovery through booking and post-service feedback.
* **External Dependencies:** Email, SMS, push notifications, file storage, and location services are provided by external systems. Payment processing is planned for a future phase.
* **Main Interactions:** Users interact with the platform through mobile applications and web dashboards. The platform interacts with external systems for communication, storage, and location services. All business logic, data management, and user-facing functionality are contained within the platform boundary.

# 5. High-Level Architecture

## 5.1 Overview

The High-Level Architecture view translates the business requirements defined in the PRD into a coherent technical structure. This section describes the overall shape of the Waselni platform, the major architectural layers, the core components, and how they interact. This view provides engineers and stakeholders with a shared mental model of the system before diving into detailed component design.

## 5.2 Architecture Style

The Waselni platform adopts the following architectural style, as documented in ADR-001:

* **Modular Monolith:** The entire backend is deployed as a single application, organized into feature-based modules with clear boundaries. This approach enables rapid MVP development, simplified deployment, and straightforward testing while maintaining the modular discipline needed for future service extraction.
* **Clean Architecture:** The codebase is organized into four layers — domain, application, infrastructure, and presentation — with strict dependency rules. Business logic resides in the innermost domain layer with zero external dependencies, ensuring it remains testable and framework-independent.
* **API First Approach:** All backend capabilities are exposed through a REST API that serves as the contract between client applications and the backend. This enables mobile and web teams to work independently against a shared interface.
* **Cloud-Ready Design:** The application is containerized with Docker and designed to run on cloud infrastructure from day one, supporting environment-based configuration, health checks, and automated deployment through CI/CD pipelines.

This architecture style fits the MVP phase because it minimizes initial complexity and deployment overhead while enforcing the modular boundaries that will enable future migration to a distributed architecture without rewriting business logic.

## 5.3 System Layers

The system is organized into the following architectural layers, following Clean Architecture conventions.

### Presentation Layer

The presentation layer contains the user-facing applications that consume the backend API:

* **Mobile Application:** A cross-platform Flutter application serving customers, Individual Service Providers, and Company users on Android and iOS devices.
* **Admin Dashboard:** A Next.js web application serving Moderators, Administrators, and Super Administrators for platform management and configuration.
* **User Interfaces:** All client applications handle rendering, local state management, and user interaction, communicating with the backend exclusively through the REST API.

### API Layer

The API layer is the single entry point for all client requests:

* **REST API:** Exposes HTTP endpoints following RESTful conventions with consistent resource naming, HTTP methods, and status codes.
* **Request Handling:** Incoming requests are validated, authenticated, and authorized before reaching application logic.
* **Authentication Validation:** JWT tokens are verified on every protected request, and RBAC permissions are checked before operations are authorized.
* **API Contracts:** Request and response schemas are defined and documented, ensuring consistent communication between clients and the backend.

### Application Layer

The application layer orchestrates business workflows by coordinating domain logic:

* **Use Cases:** Each business operation is represented as a use case that defines the steps required to fulfill a user request.
* **Business Workflows:** Complex multi-step operations such as booking creation or provider verification are orchestrated at this layer.
* **Application Services:** Cross-cutting concerns such as logging, validation, and transaction management are handled here, keeping the domain layer focused on pure business logic.

### Domain Layer

The domain layer contains the core business rules and entities of the platform:

* **Core Business Rules:** Platform-specific rules such as booking validation, review eligibility, and provider verification logic reside here.
* **Entities:** Domain objects representing the primary business concepts: User, Provider, Service, Booking, Review, Category, and Notification.
* **Domain Logic:** Business logic is implemented with zero dependencies on frameworks, databases, or external services, ensuring it remains testable and independent.

### Infrastructure Layer

The infrastructure layer implements the interfaces defined by inner layers and manages external concerns:

* **Database Access:** Repository implementations for persisting and retrieving domain entities using Prisma ORM with PostgreSQL.
* **External Integrations:** Implementations for email delivery, SMS, push notifications, file storage, and location services.
* **File Storage:** Upload and retrieval of user-generated content such as profile photos and service images.
* **Notifications:** Delivery of in-app notifications, email notifications, and push notifications through external providers.

## 5.4 Core Architectural Components

The Waselni platform consists of the following core architectural components:

* **Mobile Client:** A Flutter application providing the primary user interface for customers, Individual Service Providers, and Companies on Android and iOS.
* **Admin Dashboard:** A Next.js web application providing administrative interfaces for Moderators, Administrators, and Super Administrators.
* **Backend Application:** A NestJS application implementing the modular monolith with Clean Architecture layers, exposing a REST API and containing all business logic, data access, and integration code.
* **Database:** A PostgreSQL relational database managed through Prisma ORM, storing all platform data including users, providers, services, bookings, reviews, and notifications.
* **External Services:** Third-party services for email, SMS, push notifications, file storage, and location data, accessed through infrastructure layer implementations.

## 5.5 Communication Flow

The general communication flow follows this path:

1. **User Action:** A user performs an action in the client application (mobile app or admin dashboard).
2. **API Request:** The client application sends an HTTP request to the backend REST API.
3. **Authentication & Authorization:** The API layer validates the JWT token and checks RBAC permissions for the requested operation.
4. **Use Case Execution:** The request is routed to the appropriate application use case, which orchestrates the required business workflow.
5. **Domain Logic:** The use case invokes domain layer entities and rules to execute business logic.
6. **Infrastructure Access:** When needed, the use case calls infrastructure layer implementations for database access or external service interactions.
7. **Response:** The result flows back through the layers: infrastructure → domain → application → API → client application, where the user sees the result.

## 5.6 Architecture Benefits

The chosen architecture provides the following benefits:

* **Maintainability:** Clean Architecture's separation of concerns ensures that changes in one layer do not ripple through the system. Business logic remains isolated from framework and infrastructure changes.
* **Scalability:** The modular monolith can scale vertically for the MVP phase, and individual modules can be extracted into independent microservices as demand grows, without rewriting business logic.
* **Testability:** Domain logic is testable in isolation without infrastructure dependencies. Each layer can be tested independently with appropriate test doubles.
* **Security:** Authentication and authorization are enforced at the API layer before any business logic executes. The RBAC model ensures consistent permission enforcement across all operations.
* **Independent Evolution of Components:** Frontend and mobile teams can work independently against the API contracts. The API can evolve through versioning without breaking existing clients.

## 5.7 Future Evolution Path

The architecture supports future growth through the following evolution paths:

* **Adding New Modules:** New business domains can be added as new modules within the modular monolith, following the same Clean Architecture conventions and API patterns.
* **Extracting Services:** As the platform grows, high-traffic or specialized modules (e.g., Search, Messaging, Notifications) can be extracted into independent microservices. The modular boundaries defined today become the service boundaries for extraction.
* **Scaling Individual Components:** During the monolith phase, vertical scaling addresses increased load. When services are extracted, each can be scaled independently based on demand.
* **Introducing Additional Clients:** New client applications (e.g., a public API for third-party developers, a web customer portal, or a dedicated business dashboard) can be added by consuming the existing REST API. No backend changes are required to support new client types.

# 6. System Components

## 6.1 Overview

The Waselni platform is organized into independent business modules, each with clear responsibilities and well-defined boundaries. This modular structure follows the principles established in Section 3: each module owns a specific business domain, communicates through defined interfaces, and maintains its own data access layer. The modules documented here correspond to the functional domains defined in the Product Requirements Document and serve as the building blocks for the backend application.

## 6.2 User Management Module

The User Management module is responsible for all user identity and account lifecycle operations.

Responsibilities:

* **Registration:** Creating new user accounts for Customers, Individual Service Providers, and Companies with email or mobile number verification.
* **Authentication:** Verifying user credentials, issuing JWT access tokens and refresh tokens, managing session lifecycle.
* **Profile Management:** Creating and updating user profiles, uploading profile photos, managing contact information and preferences.
* **Roles:** Assigning and managing user roles including Customer, Individual Service Provider, Company, Moderator, Administrator, and Super Administrator.
* **Permissions:** Enforcing Role-Based Access Control (RBAC) rules and validating permissions on every protected operation.
* **Account Verification:** Email verification, phone number verification through OTP, and provider identity verification workflows.
* **Account Lifecycle:** Account activation, suspension, reactivation, and deletion with retention period support.

## 6.3 Service Catalog Module

The Service Catalog module manages the taxonomy and structure of services offered on the platform.

Responsibilities:

* **Categories:** Managing top-level service categories that define the marketplace structure.
* **Subcategories:** Managing subcategories within each category for precise service classification.
* **Service Management:** Creating, editing, publishing, unpublishing, and deleting services with soft delete support.
* **Search Metadata:** Maintaining service attributes used for search indexing, filtering, and ranking including pricing, location, availability, and tags.

## 6.4 Provider Management Module

The Provider Management module handles all provider-specific functionality for both Individual Service Providers and Companies.

Responsibilities:

* **Individual Providers:** Managing professional profiles, skills, certifications, experience, portfolio, and service areas.
* **Companies:** Managing company profiles, commercial registration, branches, team members, and business information.
* **Provider Profiles:** Creating and maintaining public-facing provider profiles visible to customers during service discovery.
* **Availability:** Configuring working hours, service availability, and booking windows.
* **Verification Status:** Managing the provider verification workflow including document submission, review, approval, and rejection.

## 6.5 Booking Module

The Booking module manages the complete booking lifecycle from request to completion.

Responsibilities:

* **Booking Creation:** Creating booking requests with service details, date, time, location, and customer notes.
* **Booking Status:** Tracking booking status through the defined flow: Pending, Accepted, Rejected, Scheduled, In Progress, Completed, Cancelled.
* **Booking History:** Maintaining a complete history of all bookings for both customers and providers.
* **Booking Lifecycle:** Managing acceptance, rejection, rescheduling, cancellation, and completion workflows with appropriate validation at each stage.

## 6.6 Messaging Module

The Messaging module enables secure communication between customers and service providers.

Responsibilities:

* **Conversations:** Managing conversation threads between platform users with support for archiving and blocking.
* **Messages:** Sending and receiving text messages with read receipts and typing indicators.
* **Attachments:** Uploading and delivering file attachments within conversations with security validation.
* **Communication History:** Storing conversation history securely with audit support for reported conversations.

## 6.7 Reviews & Ratings Module

The Reviews & Ratings module manages customer feedback and provider reputation.

Responsibilities:

* **Ratings:** Collecting numerical ratings on a defined scale after completed bookings.
* **Reviews:** Managing written reviews with submission, editing within allowed periods, and display.
* **Moderation:** Reviewing reported reviews, hiding inappropriate content, and managing the moderation workflow.
* **Reputation:** Calculating and displaying aggregate provider ratings based on verified customer feedback.

## 6.8 Notification Module

The Notification module manages the delivery of timely information to users across multiple channels.

Responsibilities:

* **Push Notifications:** Delivering mobile push notifications for booking updates, messages, and reminders through platform-specific services.
* **Email Notifications:** Sending transactional emails for account verification, password reset, booking confirmations, and administrative announcements.
* **SMS Notifications:** Delivering phone number verification codes and optional notification messages.
* **Notification Preferences:** Allowing users to control their notification delivery preferences while ensuring critical security notifications cannot be disabled.

## 6.9 Administration Module

The Administration module provides platform operators with centralized tools for managing the marketplace.

Responsibilities:

* **User Management:** Viewing, searching, suspending, and managing user accounts across all roles.
* **Provider Management:** Reviewing provider verification requests, approving or rejecting applications, and managing provider accounts.
* **Moderation:** Reviewing reported content, managing moderation cases, and enforcing platform policies.
* **Reports:** Accessing and managing user-generated reports with case tracking and resolution workflows.
* **Analytics:** Viewing platform metrics, user statistics, booking data, and operational dashboards.
* **System Configuration:** Managing service categories, platform settings, notification templates, and administrative announcements.

## 6.10 Shared Components

The following capabilities are shared across multiple modules and implemented as cross-cutting concerns:

* **Authentication:** JWT token generation, validation, and refresh token management used by all protected endpoints.
* **Authorization:** RBAC enforcement layer that validates permissions before any module operation executes.
* **Logging:** Structured logging capturing application events, errors, and operational data across all modules.
* **Validation:** Input validation utilities ensuring data integrity at API and application layers.
* **File Storage:** Upload, retrieval, and management of user-generated content used by Profile Management, Service Catalog, and Messaging modules.
* **Error Handling:** Consistent error handling patterns, error codes, and user-facing error messages across all modules.
* **Audit Logging:** Recording privileged operations, authentication events, and sensitive data changes for security and compliance.

## 6.11 Module Interaction

Modules interact through well-defined interfaces to maintain loose coupling and enforce architectural boundaries.

Key interaction rules:

* Modules communicate through application-level use cases and service interfaces, never through direct database access.
* When a module needs functionality from another module, it calls the exposed application service interface of the target module.
* Cross-module dependencies are minimized and explicitly documented. Each module is designed to be independently testable.
* Business logic remains inside the owning module. No module implements business rules that belong to another module's domain.
* The modular boundaries defined today serve as the extraction boundaries for future microservices. No module directly accesses another module's database or internal state.

## 6.12 Component Summary

The modular structure of the Waselni platform provides the following benefits:

* **Clear Ownership:** Each business domain has a single owning module with well-defined responsibilities, reducing ambiguity and preventing logic duplication.
* **Independent Development:** Teams can work on different modules in parallel with minimal coordination overhead.
* **Focused Testing:** Each module can be tested independently, improving test reliability and development velocity.
* **Future Readiness:** The modular boundaries are designed to support future extraction into microservices without requiring business logic rewrites.
* **Maintainability:** Changes to one module have minimal impact on others, reducing regression risk and technical debt accumulation.

# 7. Client Applications

## 7.1 Overview

The Waselni platform serves multiple user roles through dedicated client applications, each optimized for the specific needs of its audience. All client applications share the same backend API, ensuring consistent business logic enforcement and data integrity across the platform. This separation allows each client to focus on its specific user experience while the backend provides a unified API contract.

Three primary client applications serve the Waselni platform: a mobile application for customers and service providers, and a web-based administration dashboard for platform operators.

## 7.2 Customer Mobile Application

### Purpose

The Customer Mobile Application is the primary interface for individuals and organizations seeking professional services. It provides a seamless experience for discovering, comparing, contacting, and booking service providers through a mobile-first interface on Android and iOS devices.

### Main Responsibilities

* **User Registration and Authentication:** Creating customer accounts, secure login, password recovery, and session management.
* **Profile Management:** Managing personal profile information, profile photo, contact details, and notification preferences.
* **Service Discovery:** Browsing service categories and subcategories to explore available providers.
* **Search and Filtering:** Searching for providers by keyword, category, location, rating, and other criteria with sorting and filtering capabilities.
* **Booking Creation:** Selecting a provider, choosing a service, specifying date and time preferences, adding notes, and submitting booking requests.
* **Booking Tracking:** Viewing the status of active bookings, accessing booking history, and managing cancellations.
* **Messaging:** Communicating with providers through in-app messaging with support for text, images, and file sharing.
* **Reviews and Ratings:** Submitting ratings and written reviews after completed bookings, and viewing provider reputation scores.
* **Notifications:** Receiving push notifications for booking updates, messages, and platform announcements.
* **Account Settings:** Managing password, language preferences, notification settings, privacy options, and account deletion requests.

## 7.3 Service Provider Mobile Application

### Purpose

The Service Provider Mobile Application serves Individual Service Providers and Companies, providing tools to manage their professional presence, services, bookings, and customer relationships. While sharing the same mobile application codebase as the customer app, it unlocks provider-specific features based on the user's role.

### Main Responsibilities

* **Provider Registration:** Completing provider registration, submitting verification documents, and managing the verification process.
* **Profile Management:** Managing professional profile including title, biography, skills, certifications, portfolio, and service areas.
* **Service Management:** Creating, editing, publishing, unpublishing, and managing services with pricing, descriptions, and images.
* **Availability Management:** Configuring working hours, service availability, booking windows, and service coverage areas.
* **Booking Management:** Viewing incoming booking requests, accepting or rejecting bookings, rescheduling, and updating booking status.
* **Customer Communication:** Communicating with customers through in-app messaging for booking coordination and inquiries.
* **Review Monitoring:** Viewing received ratings and reviews, and responding where platform policy allows.
* **Notifications:** Receiving notifications for new booking requests, booking updates, messages, and platform announcements.
* **Provider Statistics:** Viewing performance metrics including booking volume, acceptance rate, response time, and customer ratings.

## 7.4 Administration Dashboard

### Purpose

The Administration Dashboard is a web-based application serving Moderators, Administrators, and Super Administrators. It provides centralized tools for managing the platform, monitoring operations, moderating content, and configuring system settings.

### Main Responsibilities

* **User Management:** Viewing, searching, filtering, suspending, and managing user accounts across all roles.
* **Provider Management:** Reviewing provider verification applications, approving or rejecting submissions, and managing provider accounts and services.
* **Content Moderation:** Reviewing reported services, reviews, messages, and user profiles, taking moderation actions according to platform policies.
* **Booking Monitoring:** Viewing platform-wide booking activity, investigating disputes, and accessing booking details.
* **Reports:** Managing user-generated reports with case tracking, investigation, and resolution workflows.
* **Analytics:** Accessing platform analytics including user growth, booking trends, provider activity, and operational dashboards.
* **System Configuration:** Managing service categories, notification templates, platform settings, and administrative announcements.
* **Role Management:** Assigning and managing administrator and moderator roles and permissions.
* **Audit Log Review:** Accessing audit logs for security events, administrative actions, and privileged operations.

## 7.5 Shared Client Capabilities

The following capabilities are common across all client applications:

* **Authentication:** Secure login with JWT token management, automatic token refresh, and secure credential storage.
* **Authorization:** Role-based access control enforced on the client side for UI visibility, with all security enforcement on the backend.
* **Notifications:** Receiving and displaying push notifications, in-app notification banners, and notification history.
* **Error Handling:** Consistent error display patterns, user-friendly error messages, and graceful recovery from network failures.
* **Session Management:** Handling token expiration, automatic logout, and secure session restoration.
* **Offline Awareness:** Detecting network connectivity changes and providing appropriate user feedback when offline, with graceful degradation where applicable.
* **Localization:** Support for Arabic and English languages with proper Right-to-Left (RTL) and Left-to-Right (LTR) layout handling.
* **Accessibility:** Following accessibility best practices to ensure the platform is usable by the widest possible audience.

## 7.6 Communication Model

Client applications follow a strict communication model to ensure security, data consistency, and business rule enforcement:

* **No Direct Client-to-Client Communication:** Client applications never communicate directly with each other. All data exchange between users occurs through the backend.
* **All Communication Through Backend APIs:** Every operation performed by a client application is executed through the backend REST API. There are no direct database connections from client applications.
* **Backend Validates Permissions:** The backend validates authentication and authorization for every API request. Client-side permission checks are used only for UI convenience and are never relied upon for security.
* **Backend Enforces Business Rules:** All business logic, validation rules, and data integrity constraints are enforced on the backend. Client applications present the results of backend operations.
* **Backend Coordinates Data Consistency:** The backend is the single source of truth for all platform data. Client applications display data retrieved from the API and send updates through the API, ensuring consistency across all clients.

## 7.7 Client Application Summary

The Waselni platform serves its users through three primary client applications, each designed for its specific audience while sharing a common backend:

* **Customer Mobile Application:** Serves end-users seeking professional services, providing discovery, booking, communication, and feedback capabilities.
* **Service Provider Mobile Application:** Serves Individual Service Providers and Companies, providing service management, booking handling, and performance tracking.
* **Administration Dashboard:** Serves Moderators, Administrators, and Super Administrators, providing platform management, moderation, and analytics tools.

The separation of client applications provides several benefits:
* Each client is optimized for its specific user role and use case.
* The backend API serves as a single consistent contract for all clients.
* New client applications can be added by consuming the existing API without backend changes.
* Business logic and security remain centralized in the backend, preventing duplication and inconsistency.

Future client applications may include a public-facing web portal, a dedicated corporate customer interface, and third-party API integrations.

# 8. Backend Services

## 8.1 Overview

The backend is implemented as a Modular Monolith composed of independent business services that communicate through application interfaces while sharing a common deployment unit. Each service corresponds to a business module as defined in Section 6 and owns its domain logic, data access, and business rules. The backend exposes its capabilities through a REST API layer that all client applications consume.

## 8.2 API Layer

The API layer is the single entry point for all client requests and is responsible for:

* **Request Routing:** Mapping incoming HTTP requests to the appropriate controller and application service based on the endpoint and HTTP method.
* **Authentication Validation:** Verifying JWT tokens on every protected request and extracting user identity for downstream use.
* **Authorization Checks:** Enforcing RBAC permissions before any business operation executes, ensuring the requesting user has the required role and permissions.
* **Input Validation:** Validating request payloads, query parameters, and path parameters against defined schemas before passing data to application services.
* **Response Formatting:** Structuring API responses consistently with appropriate HTTP status codes, error formats, and pagination metadata.
* **Error Handling:** Catching and translating exceptions into user-friendly error responses with appropriate status codes and error messages.
* **API Versioning:** Supporting API versioning through URL prefixes or headers to enable backward-compatible evolution of the API contract.

Controllers in the API layer must remain thin. They are responsible only for HTTP concerns — parsing requests, validating input, and formatting responses. All business logic is delegated to application services in the service layer.

## 8.3 User Service

The User Service manages all user identity, authentication, and account lifecycle operations.

Responsibilities:

* **Registration:** Creating new user accounts with email or mobile number, password hashing, and initial role assignment.
* **Login:** Authenticating users with credentials, issuing JWT access tokens and refresh tokens, and managing token lifecycle.
* **Token Management:** Validating access tokens, refreshing expired tokens, and revoking tokens on logout or security events.
* **Profile Management:** Creating and updating user profiles, managing profile photos, contact information, and preferences.
* **Role Management:** Assigning and managing user roles, enforcing the single-primary-role rule, and validating role transitions.
* **Account Verification:** Managing email verification, phone number OTP verification, and provider identity verification workflows.
* **Session Management:** Tracking active sessions, detecting suspicious activity, and enforcing session expiration policies.

## 8.4 Service Catalog Service

The Service Catalog Service manages the taxonomy and structure of services offered on the platform.

Responsibilities:

* **Category Management:** Creating, updating, and organizing top-level service categories that define the marketplace structure.
* **Subcategory Management:** Managing subcategories within each category for precise service classification and navigation.
* **Service CRUD:** Creating, reading, updating, and deleting services with support for soft delete and recovery.
* **Service Publishing:** Managing service visibility states including draft, published, unpublished, and suspended.
* **Search Metadata:** Maintaining service attributes used for search indexing, filtering, and ranking including pricing, location, availability, and tags.
* **Service Visibility Rules:** Enforcing business rules that determine which services are visible in search results based on provider verification status, service state, and platform policies.

## 8.5 Provider Service

The Provider Service handles all provider-specific functionality for both Individual Service Providers and Companies.

Responsibilities:

* **Individual Provider Profiles:** Managing professional profiles including title, biography, skills, certifications, experience, portfolio, and service areas.
* **Company Profiles:** Managing company profiles including commercial registration, tax information, branches, team members, and business details.
* **Provider Verification:** Managing the verification workflow including document submission, administrative review, approval, rejection, and re-verification.
* **Availability Management:** Configuring working hours, service availability windows, booking lead times, and service coverage areas.
* **Provider Statistics:** Calculating and exposing performance metrics such as booking volume, acceptance rate, response time, and customer ratings.
* **Provider Settings:** Managing provider-specific preferences including notification settings, service area configuration, and business hours.

## 8.6 Booking Service

The Booking Service is a core business service that manages the complete booking lifecycle from request to completion.

Responsibilities:

* **Booking Creation:** Validating and creating booking requests with service details, date, time, location, and customer notes.
* **Booking Validation:** Enforcing business rules including availability checks, provider eligibility, customer account status, and service state validation.
* **Status Transitions:** Managing the booking status flow: Pending, Accepted, Rejected, Scheduled, In Progress, Completed, Cancelled, with validation at each transition.
* **Booking History:** Maintaining a complete audit trail of all booking status changes, communications, and actions.
* **Booking Cancellation:** Handling cancellation requests from customers and providers with appropriate validation and notification.
* **Completion Processing:** Marking bookings as completed, triggering review eligibility, and updating provider statistics.

## 8.7 Messaging Service

The Messaging Service enables secure communication between customers and service providers.

Responsibilities:

* **Conversation Management:** Creating and managing conversation threads between platform users with support for archiving and blocking.
* **Message Delivery:** Sending and receiving text messages with read receipts and typing indicators.
* **Attachment Metadata:** Managing file attachment metadata within conversations, delegating actual file storage to the shared file storage infrastructure.
* **Read Status:** Tracking message read status for delivery confirmation and user experience.
* **Communication History:** Storing conversation history securely with audit support for reported conversations and compliance requirements.

Real-time message delivery (WebSockets) may be added in a future phase. The initial implementation will use polling or token-based notification triggers.

## 8.8 Review Service

The Review Service manages customer feedback and provider reputation.

Responsibilities:

* **Review Creation:** Creating reviews after completed bookings with rating and optional written feedback.
* **Rating Calculation:** Calculating aggregate provider ratings based on verified customer reviews.
* **Review Moderation:** Managing the review moderation workflow including reporting, review, hiding, and removal of inappropriate content.
* **Reputation Aggregation:** Computing and exposing provider reputation metrics including average rating, review count, and rating distribution.
* **Review Reporting:** Handling user reports against reviews and managing the resolution workflow.

## 8.9 Notification Service

The Notification Service manages the creation, coordination, and delivery of notifications across multiple channels.

Responsibilities:

* **Notification Creation:** Generating notifications for platform events such as booking updates, messages, and account activities.
* **Delivery Coordination:** Selecting the appropriate delivery channels based on notification type, user preferences, and channel availability.
* **Push Notifications:** Coordinating delivery of mobile push notifications through platform-specific services.
* **Email Notifications:** Coordinating delivery of transactional emails through the email service provider.
* **SMS Notifications:** Coordinating delivery of SMS messages for verification codes and critical alerts.
* **User Preferences:** Respecting user notification preferences while ensuring critical security notifications are always delivered.
* **Retry Handling:** Implementing retry logic for failed notification deliveries with appropriate backoff strategies.

The actual delivery channel implementations (email provider, SMS provider, push notification service) are infrastructure concerns managed by the infrastructure layer. The Notification Service focuses on business logic: what to send, to whom, and through which channel.

## 8.10 Administration Service

The Administration Service provides platform operators with centralized capabilities for managing the marketplace.

Responsibilities:

* **User Administration:** Viewing, searching, filtering, suspending, and managing user accounts across all roles.
* **Provider Administration:** Reviewing provider verification applications, approving or rejecting submissions, and managing provider accounts and services.
* **Moderation:** Reviewing reported content, managing moderation cases, and enforcing platform policies across services, reviews, messages, and user profiles.
* **Reports:** Managing user-generated reports with case tracking, investigation, and resolution workflows.
* **Analytics:** Aggregating and exposing platform metrics including user growth, booking trends, provider activity, and operational statistics.
* **Role Management:** Assigning and managing administrator and moderator roles and permissions.
* **Audit Log Access:** Providing access to audit logs for security events, administrative actions, and privileged operations.
* **System Configuration:** Managing service categories, platform settings, notification templates, and administrative announcements.

## 8.11 Shared Infrastructure Services

The following capabilities are shared across all backend services and implemented as cross-cutting infrastructure:

* **Database Access:** Repository implementations using Prisma ORM for data persistence and retrieval, with connection pooling and query optimization.
* **File Storage:** Upload, retrieval, and management of user-generated content including profile photos, service images, and verification documents.
* **Logging:** Structured logging capturing application events, errors, and operational data with configurable log levels and centralized aggregation.
* **Audit Logging:** Recording privileged operations, authentication events, and sensitive data changes for security and compliance.
* **Configuration:** Environment-based configuration management for application settings, feature flags, and external service credentials.
* **Security Utilities:** Password hashing, encryption, token generation, and input sanitization utilities used across all services.
* **Background Processing:** Queue-based processing for non-real-time operations such as notification delivery, email sending, and data aggregation.
* **Rate Limiting:** Request rate limiting to protect APIs from abuse and ensure fair resource allocation across clients.

## 8.12 Service Interaction Rules

Backend services follow strict interaction rules to maintain modular boundaries and prevent architectural drift:

* **Services Communicate Through Interfaces:** Services interact through well-defined application service interfaces, never through direct database access or shared internal state.
* **No Direct Database Access Across Services:** Each service owns its data access layer. No service reads or writes to another service's database tables.
* **Shared Entities Accessed Through Owning Service:** When a service needs data owned by another service, it calls the owning service's application interface. Data is never accessed directly.
* **Cross-Service Operations Coordinated at Application Level:** Operations that span multiple services are orchestrated by application-level use cases that coordinate the individual service calls.
* **Circular Dependencies Are Prohibited:** Service dependency graphs must remain acyclic. If a circular dependency is detected, the design must be refactored to introduce a shared abstraction or restructure the service boundaries.

## 8.13 Transaction Boundaries

Transaction management follows these principles to maintain data consistency while avoiding distributed transaction complexity:

* **Each Request Has a Clear Transaction Boundary:** Database transactions are scoped to a single request and a single service operation. Transactions begin at the application service boundary and commit or roll back before the response is returned.
* **Database Consistency Maintained Within the Owning Service:** Each service is responsible for maintaining the consistency of its own data. Referential integrity is enforced through application logic and database constraints within the service boundary.
* **Long-Running Workflows Designed for Future Asynchronous Processing:** Operations that involve multiple steps or external service calls (e.g., provider verification, notification delivery) are designed to support future migration to asynchronous, event-driven processing. The initial implementation may use synchronous calls with the understanding that these will be extracted into background jobs as the platform scales.
* **Distributed Transactions Are Not Used:** The architecture avoids distributed transactions across service boundaries. When data consistency across services is required, it is achieved through application-level coordination and eventual consistency patterns.

## 8.14 Backend Service Summary

| Service | Primary Responsibility | Key Data Owned |
|---------|----------------------|----------------|
| User Service | User identity, authentication, and account lifecycle | Users, roles, sessions, verification tokens |
| Service Catalog Service | Service taxonomy and structure | Categories, subcategories, services |
| Provider Service | Provider profiles and verification | Provider profiles, verification documents, availability |
| Booking Service | Booking lifecycle management | Bookings, booking status history |
| Messaging Service | Customer-provider communication | Conversations, messages, attachments |
| Review Service | Customer feedback and reputation | Reviews, ratings, moderation records |
| Notification Service | Notification creation and delivery coordination | Notifications, delivery logs, preferences |
| Administration Service | Platform management and operations | Moderation cases, reports, audit logs, configuration |

# 9. Database Layer

## 9.1 Overview

The Database Layer provides the persistent storage foundation for the Waselni platform. It is responsible for maintaining data integrity, consistency, and reliability across all business entities. The database serves as the single source of truth for all platform data, with access controlled and mediated through the backend services layer. Design decisions for the database layer are documented in ADR-003 (Database Strategy) and ADR-001 (Overall Software Architecture).

## 9.2 Database Architecture

The Waselni platform uses a relational database architecture with PostgreSQL as the database management system. Key characteristics of the database architecture include:

* **Relational Database Architecture:** Data is organized into tables with defined relationships, ensuring referential integrity and supporting complex queries across related entities.
* **Centralized PostgreSQL Database:** A single PostgreSQL instance serves the modular monolith during the MVP phase, with all backend services accessing the same database through their own repository implementations.
* **Modular Ownership of Data:** While the database is physically centralized, logical ownership is divided by service. Each backend service owns specific tables and is responsible for maintaining their schema and integrity.
* **Strong Consistency for Transactional Operations:** The database provides ACID transaction guarantees for booking creation, payment processing (future), and other operations that require strong consistency.
* **Cloud-Ready Deployment:** The database is designed to run on cloud-managed PostgreSQL services, supporting automated backups, high availability configurations, and future migration to read replicas and partitioning.

## 9.3 Data Ownership

Data ownership follows the modular boundaries established in the backend services layer:

* **Each Backend Service Owns Its Business Entities:** The User Service owns user accounts and profiles. The Booking Service owns bookings. The Review Service owns reviews. Ownership is exclusive and unambiguous.
* **Other Services Must Access Data Only Through the Owning Service:** When a service needs data owned by another service (e.g., the Booking Service needs user information), it calls the owning service's application interface rather than accessing the database directly.
* **Direct Cross-Module Table Access Is Prohibited:** No service reads or writes to database tables owned by another service. This rule is enforced through code reviews and architectural governance.
* **Clear Ownership Reduces Coupling:** By ensuring each table has a single owning service, the architecture prevents tight coupling between modules and preserves the ability to extract services into independent deployments in the future.

## 9.4 Data Access Strategy

Backend services access the database through a consistent data access strategy:

* **Prisma ORM:** All database access is managed through Prisma, which provides type-safe database queries, schema management, and migration capabilities. Prisma generates a type-safe client based on the schema definition, ensuring compile-time validation of database queries.
* **Repository Pattern:** Each service implements repository interfaces that abstract database access behind domain-focused abstractions. The repository pattern allows domain logic to remain independent of the specific database technology.
* **Transactions:** Database transactions are managed at the application service level. Each business operation that modifies data is wrapped in a transaction to ensure atomicity and consistency.
* **Validation Before Persistence:** All data is validated at the API layer and application layer before being persisted. The database enforces additional constraints as a secondary defense layer.
* **Separation Between Domain and Persistence:** Domain entities are distinct from database models. Prisma schemas define the persistence model, while domain entities in the domain layer represent business concepts without database-specific concerns. Mapping between the two occurs in the repository implementations.

## 9.5 Data Integrity

Data integrity is maintained through multiple layers of enforcement:

* **Primary Keys:** Every table has a defined primary key. UUID primary keys are used for all business entities to support distributed scenarios and prevent enumeration attacks.
* **Foreign Keys:** Relationships between tables are enforced through foreign key constraints at the database level, ensuring referential integrity.
* **Constraints:** Unique constraints, check constraints, and not-null constraints are applied at the database level to enforce data quality rules.
* **Referential Integrity:** The database enforces referential integrity for all defined relationships. Orphan records are prevented through cascade or restrict rules on foreign keys.
* **Transactions:** ACID transactions ensure that related data changes are committed or rolled back atomically, preventing partial updates that could leave the database in an inconsistent state.
* **Optimistic Validation Where Appropriate:** Optimistic concurrency control is used for operations where conflicts are rare, avoiding the overhead of pessimistic locking while maintaining data consistency.

## 9.6 Performance Strategy

Database performance is maintained through the following strategies:

* **Proper Indexing:** Indexes are created on columns used in WHERE clauses, JOIN conditions, and ORDER BY operations. Index strategy is reviewed and optimized as query patterns evolve.
* **Query Optimization:** Database queries are analyzed for performance, with slow queries identified and optimized through query planning, index tuning, and query restructuring.
* **Pagination:** All list endpoints use cursor-based or offset-based pagination to limit result sets and prevent memory exhaustion. Page sizes are defined and enforced.
* **Efficient Filtering:** Filtering operations are designed to leverage database indexes and avoid full table scans. Filter combinations are analyzed for performance impact.
* **Caching Readiness:** Frequently accessed read data (e.g., service categories, provider summaries) is identified for future caching to reduce database load. The architecture supports introducing a caching layer without significant changes.
* **Read Optimization:** Read-heavy operations are optimized through selective column retrieval, eager loading strategies, and denormalization where appropriate for query performance.

## 9.7 Backup & Recovery Principles

Data protection and recovery capability are fundamental requirements for the database layer:

* **Regular Backups:** Automated backups are performed on a defined schedule to ensure data can be restored in the event of failure or data loss.
* **Recovery Procedures:** Documented recovery procedures define the steps required to restore the database from backups, including point-in-time recovery capability.
* **Backup Verification:** Backups are periodically tested by restoring to a non-production environment to verify data integrity and recovery process correctness.
* **Disaster Readiness:** Backup data is stored in a separate location from the primary database to protect against site-level failures.
* **Data Durability:** Database write operations are confirmed only after data is safely persisted to durable storage, preventing data loss in the event of a system failure.

## 9.8 Database Security

Database access and data storage are protected through multiple security measures:

* **Least Privilege:** Database credentials are scoped to the minimum permissions required for each service. Application database users have access only to the tables and operations they need.
* **Secure Credentials:** Database credentials are stored securely using environment-based configuration or a secrets management service, never hardcoded in source code or configuration files.
* **Encryption in Transit:** All connections between backend services and the database are encrypted using TLS, preventing unauthorized interception of data in transit.
* **Encryption at Rest:** Sensitive data is encrypted at the storage level, protecting against unauthorized access to physical storage media.
* **Audit Logging:** Database access and schema changes are logged for security monitoring and compliance purposes.
* **Access Monitoring:** Database access patterns are monitored for unusual activity that may indicate a security incident.

## 9.9 Future Database Evolution

The database architecture is designed to support future growth through the following evolution paths:

* **Read Replicas:** As read traffic increases, read replicas can be introduced to offload read queries from the primary database instance, improving read performance and scalability.
* **Partitioning:** Large tables (e.g., bookings, messages, notifications) can be partitioned by date or region to improve query performance and manageability.
* **Sharding:** If data volume exceeds the capacity of a single database instance, sharding can be introduced to distribute data across multiple database instances based on a sharding key.
* **Archive Strategies:** Historical data that is infrequently accessed can be moved to archival storage to reduce the size of the active database and improve query performance.
* **Analytics Databases:** A separate analytics database or data warehouse can be introduced for reporting and business intelligence workloads, preventing analytical queries from impacting transactional performance.

These evolution paths are not part of the MVP scope but are supported by the architectural decisions made during initial design.

## 9.10 Database Layer Summary

The Database Layer provides the foundation for data persistence, integrity, and reliability across the Waselni platform:

* **Architectural Role:** The database serves as the single source of truth for all platform data, accessed exclusively through backend services with no direct client database connections.
* **Ownership Model:** Each backend service owns its business entities, with cross-service data access mediated through application interfaces rather than direct database access.
* **Security:** Data is protected through encryption in transit and at rest, least-privilege access controls, secure credential management, and audit logging.
* **Scalability:** The architecture supports vertical scaling during the MVP phase and is designed for future read replicas, partitioning, and sharding as the platform grows.
* **Reliability:** Automated backups, recovery procedures, and ACID transaction guarantees ensure data durability and consistency.

# 10. Authentication & Authorization

## 10.1 Overview

Authentication and Authorization form the security foundation of the Waselni platform. Authentication verifies the identity of every user accessing the system, while Authorization determines what actions each authenticated user is permitted to perform. Together, they protect user accounts, business operations, and platform resources from unauthorized access. The authentication and authorization strategy is documented in ADR-004 (Authentication & Authorization Strategy) and ADR-001 (Overall Software Architecture).

## 10.2 Identity Model

The Waselni platform supports the following user identities, each representing a distinct role with specific permissions:

* **Customer:** An individual or organization seeking professional services. Customers can register, search for providers, create bookings, communicate, and submit reviews.
* **Individual Service Provider:** A verified professional offering services through the platform. Providers can manage their profile, publish services, and handle bookings.
* **Company:** A registered business entity that provides services and may manage multiple staff members. Companies inherit provider capabilities with additional business management features.
* **Moderator:** A platform operator responsible for reviewing reported content, moderating reviews and messages, and enforcing community guidelines.
* **Administrator:** A platform operator with broad management capabilities including user management, provider verification, content moderation, and system configuration.
* **Super Administrator:** A platform operator with unrestricted access to all platform resources, system settings, and administrative functions.

Every authenticated user has exactly one primary identity. A user may hold only one primary role per account, as enforced by business rules. The identity model supports future role types without requiring architectural changes.

## 10.3 Authentication Strategy

Authentication is the process of verifying that users are who they claim to be. The Waselni platform uses the following authentication strategy:

* **JWT Access Tokens:** Upon successful authentication, the backend issues a signed JWT access token containing the user's identity, role, and permissions. This token is included in the Authorization header of every API request to authenticate the user.
* **Refresh Tokens:** A long-lived refresh token is issued alongside the access token. When the access token expires, the client can use the refresh token to obtain a new access token without requiring the user to re-enter credentials.
* **Secure Login:** Users authenticate by providing their registered email or mobile number and password. Credentials are verified against securely stored hashed passwords.
* **Secure Logout:** On logout, the refresh token is revoked, preventing further token renewal. The access token continues to be valid until its natural expiration.
* **Session Expiration:** Access tokens have a short expiration time (minutes to hours) to limit the impact of token compromise. Refresh tokens have a longer expiration time (days) and can be revoked individually.
* **Token Renewal:** The refresh token flow allows clients to obtain new access tokens transparently without user intervention, providing a seamless experience while maintaining security.
* **Account Verification Requirements:** Only verified accounts can access protected platform features. Unverified accounts are restricted to browsing public information and completing the verification process.

## 10.4 Authorization Strategy

Authorization determines what actions an authenticated user is permitted to perform. The Waselni platform uses the following authorization strategy:

* **Role-Based Access Control (RBAC):** Permissions are assigned to roles, and roles are assigned to users. Each API endpoint and business operation specifies the minimum role required for access. RBAC ensures consistent permission enforcement across the entire platform.
* **Permission Validation:** Before any protected operation executes, the authorization layer validates that the authenticated user's role has the required permission. If the permission is not granted, the request is denied with an appropriate error response.
* **Resource Ownership Validation:** In addition to role-based permissions, certain operations require resource ownership validation. For example, a user can only edit their own profile, and a provider can only manage their own services. Ownership checks are enforced at the application service level.
* **Least Privilege Principle:** Each role is granted the minimum permissions required to perform its functions. No role receives unnecessary permissions. This principle limits the potential impact of compromised accounts and reduces the attack surface.
* **Protected Endpoints:** All API endpoints that modify data or access sensitive information are protected. Public endpoints are limited to browsing public service information and registration. Every protected request undergoes authentication and authorization validation before reaching business logic.

## 10.5 Session Management

Session management controls the lifecycle of authenticated user sessions across the platform:

* **Session Lifecycle:** A session begins when a user successfully authenticates and receives access and refresh tokens. The session continues through token renewal and ends when the user logs out, the refresh token expires, or the session is revoked.
* **Token Expiration:** Access tokens expire after a short duration, limiting the window of vulnerability if a token is compromised. Refresh tokens expire after a longer duration, after which the user must re-authenticate.
* **Refresh Flow:** When an access token expires, the client sends the refresh token to a dedicated token refresh endpoint. If the refresh token is valid and not revoked, the backend issues a new access token. This flow is transparent to the user.
* **Session Revocation:** Sessions can be revoked by invalidating the refresh token. This occurs on explicit logout, password change, account suspension, or administrative action. Revoked sessions cannot obtain new access tokens.
* **Multiple Device Support:** Users can be authenticated on multiple devices simultaneously. Each device maintains its own token pair. Sessions can be managed and revoked individually from the user's account settings.
* **Forced Logout Scenarios:** Sessions are forcibly terminated in scenarios such as account suspension, role change, password reset, or security events. Affected users must re-authenticate to continue using the platform.

## 10.6 Account Verification

Account verification ensures that users are who they claim to be and that their contact information is valid:

* **Email Verification:** After registration, users receive a verification email containing a unique verification link or code. Clicking the link or entering the code confirms the email address and activates the account for protected features.
* **Phone Verification:** Users can verify their mobile phone number through an OTP (One-Time Password) sent via SMS. The OTP has a limited validity period and can be resent a limited number of times to prevent abuse.
* **Provider Verification:** Service providers undergo an additional verification process to confirm their professional identity, qualifications, and legitimacy. This process may involve document submission, administrative review, and approval or rejection.
* **Administrative Approval Where Applicable:** Certain provider categories or company registrations may require manual administrative approval before the account becomes fully active. The verification workflow supports both automated and manual review steps.

## 10.7 Password & Credential Security

User credentials are protected through multiple security measures:

* **Secure Password Hashing:** Passwords are never stored in plain text. They are hashed using a modern, computationally expensive hashing algorithm designed for credential storage. Hashing ensures that even if the database is compromised, passwords remain protected.
* **Password Policy:** The platform enforces a password policy requiring minimum length, complexity (uppercase, lowercase, digits, special characters), and regular rotation where required by security policy.
* **Credential Protection:** Credentials are never exposed in logs, error messages, API responses, or URLs. Authentication endpoints use secure communication channels and are protected against brute-force attacks through rate limiting.
* **Secret Management:** JWT signing keys, database credentials, and external service API keys are stored securely using environment-based configuration or a secrets management service. Secrets are never hardcoded in source code or configuration files.
* **Secure Reset Workflow:** Forgotten passwords can be reset through a secure workflow that verifies the user's identity via email or SMS before allowing the password change. Reset links and codes have limited validity periods.

## 10.8 Audit & Security Events

Authentication and authorization events are logged for security monitoring, incident response, and compliance:

* **Login Events:** Successful and failed login attempts are logged with timestamp, user identifier, IP address, and device information.
* **Failed Authentication:** Repeated failed authentication attempts are logged and may trigger account lockout or additional verification requirements.
* **Privilege Changes:** Changes to user roles, permissions, and account status are logged with the identity of the administrator who performed the change and the reason for the change.
* **Sensitive Actions:** Privileged operations such as account suspension, provider verification decisions, and system configuration changes are logged with full audit trail.
* **Security Audit Logs:** Audit logs are protected from unauthorized modification and are retained according to applicable business and legal requirements. Logs are accessible only to authorized administrators.

## 10.9 Future Authentication Evolution

The authentication architecture is designed to support future enhancements without requiring fundamental changes:

* **OAuth Providers:** Support for authentication through third-party OAuth providers (e.g., Google, Apple, Facebook) can be added to simplify the registration and login process for users.
* **Single Sign-On (SSO):** Enterprise users may benefit from SSO integration, allowing them to authenticate using their organization's identity provider.
* **Passkeys:** Passwordless authentication using passkeys (FIDO2/WebAuthn) can be introduced to provide a more secure and convenient authentication experience.
* **Enterprise Identity Providers:** Support for enterprise identity providers (e.g., Microsoft Entra ID, Okta) can be added for organizational accounts and corporate clients.

These enhancements are not part of the MVP scope but are supported by the architectural decisions made during initial design.

## 10.10 Authentication Summary

The Authentication and Authorization layer provides the security foundation for the Waselni platform:

* **Identity Model:** Six distinct user roles with clearly defined permissions, supporting the principle of least privilege and future role expansion.
* **Authentication:** JWT-based authentication with access and refresh tokens, secure login and logout, session management, and account verification workflows.
* **Authorization:** Role-Based Access Control (RBAC) with permission validation, resource ownership checks, and consistent enforcement across all API endpoints.
* **Security:** Password hashing, credential protection, secret management, rate limiting, and comprehensive audit logging for security events.
* **Future Readiness:** The architecture supports future enhancements including OAuth providers, SSO, passkeys, and enterprise identity providers without requiring fundamental changes.

# 11. File Storage & Media Management

## 11.1 Overview

The File Storage & Media Management layer handles all user-uploaded content across the Waselni platform. It provides a consistent, secure, and efficient mechanism for storing, retrieving, and managing binary files such as images, documents, and attachments. This layer abstracts the underlying storage infrastructure behind a unified interface, ensuring that business logic remains independent of specific storage technologies.

## 11.2 Supported Media Types

The platform supports the following categories of user-uploaded media:

* **Profile Images:** User profile photos for customers, service providers, and administrators.
* **Provider Profile Images:** Professional images associated with provider profiles, including portfolio samples.
* **Company Logos:** Business logos uploaded by Company accounts for their profiles.
* **Service Images:** Images associated with service listings, showcasing the service offering.
* **Chat Attachments:** Files shared within in-app conversations between customers and providers.
* **Administrative Documents:** Verification documents, commercial registrations, and other business records submitted during provider verification.
* **Future Media Types:** The architecture supports adding new media types (e.g., video introductions, service videos, certification documents) without requiring structural changes.

Supported file formats, maximum file sizes, and validation rules are defined centrally in the platform configuration and can be updated without code changes.

## 11.3 Upload Workflow

The file upload lifecycle follows a consistent workflow across all media types:

1. **File Selection:** The user selects a file through the client application interface.
2. **Validation:** The client performs initial validation (file type, size) before uploading. The backend performs comprehensive validation after receiving the file.
3. **Upload:** The file is uploaded to the backend API, which streams it to the storage infrastructure.
4. **Storage:** The file is persisted to the storage layer with a unique identifier. The original filename is preserved for display purposes.
5. **Metadata Registration:** File metadata (identifier, original name, size, MIME type, upload timestamp, owner) is stored in the database, linked to the owning entity.
6. **Retrieval:** Files are retrieved by their unique identifier through the API. Direct file system access from client applications is not permitted.
7. **Replacement:** When a user updates a file (e.g., new profile photo), the new file is uploaded and the metadata is updated. The previous file may be retained or scheduled for cleanup.
8. **Deletion:** Files can be deleted through the API, which removes the metadata reference and marks the file for cleanup in the storage layer.

## 11.4 Storage Strategy

The file storage strategy follows these architectural principles:

* **Centralized Storage Abstraction:** All file operations are accessed through a unified storage interface in the infrastructure layer. Business services interact with this interface without knowledge of the underlying storage technology.
* **Separation Between Business Data and Binary Files:** Binary files are stored separately from the relational database. The database stores only metadata references, not the file binaries themselves.
* **Metadata Stored in the Database:** File metadata including identifier, original name, size, MIME type, upload timestamp, and ownership information is stored in the database, enabling efficient querying and management.
* **Files Referenced by Identifiers:** Files are referenced in the database by unique identifiers rather than file paths or URLs. This decouples the business data from the physical storage location and enables storage provider changes without data migration.
* **Cloud-Ready Storage Architecture:** The storage abstraction is designed for cloud-based object storage services, supporting high durability, availability, and scalability from the outset.

## 11.5 Security Principles

File storage security is enforced through multiple layers:

* **File Validation:** All uploaded files are validated for type, size, and content integrity before being accepted. Invalid files are rejected with clear error messages.
* **File Size Limits:** Maximum file sizes are defined per media type and enforced at both client and server levels to prevent resource exhaustion.
* **Allowed File Types:** Only explicitly allowed file types are accepted. The allowed types list is configurable and can be updated as platform requirements evolve.
* **Malware Scanning Readiness:** The architecture supports integration with malware scanning services to inspect uploaded files before they are made accessible to other users.
* **Secure Access Control:** File access is authenticated and authorized. Users can only access files they own or files that are publicly associated with visible platform content.
* **Ownership Validation:** File operations validate that the requesting user owns the file or has the required permissions. Unauthorized access attempts are logged and rejected.

## 11.6 Performance Considerations

File storage performance is addressed through the following strategies:

* **Optimized Uploads:** File uploads are streamed directly to the storage layer without intermediate buffering in the application server, reducing memory usage and improving reliability.
* **Efficient Downloads:** Files are served through optimized download paths, with support for range requests and progressive download where applicable.
* **Image Optimization Readiness:** The architecture supports future integration with image optimization services for automatic resizing, compression, and format conversion.
* **Lazy Loading Readiness:** Client applications are designed to load images lazily, requesting files only when they enter the viewport, reducing bandwidth usage and improving page load times.
* **CDN Readiness:** The storage architecture supports integration with Content Delivery Networks (CDNs) for efficient global file distribution, reducing latency for users in different geographic regions.
* **Caching Readiness:** Frequently accessed files can be cached at the CDN or application level to reduce storage access costs and improve retrieval performance.

## 11.7 File Lifecycle Management

Files are managed throughout their lifecycle to ensure efficient storage utilization and compliance:

* **Version Replacement:** When a file is replaced (e.g., updated profile photo), the new version is stored and the metadata is updated. The previous version may be retained temporarily for rollback capability.
* **Soft Deletion Where Applicable:** Files may be soft-deleted, marking them as inactive while retaining the binary data for a defined retention period. This supports recovery in case of accidental deletion.
* **Cleanup of Orphaned Files:** Files that are no longer referenced by any active database record are identified and scheduled for cleanup to prevent storage waste.
* **Retention Policies:** Retention policies define how long files are kept after deletion or replacement. Policies are configurable per media type and compliance requirements.
* **Recovery Readiness:** Soft-deleted files can be recovered within the retention period. Permanent deletion occurs only after the retention period expires.

## 11.8 Future Evolution

The file storage architecture is designed to support future enhancements:

* **Video Support:** The platform can be extended to support video uploads for provider introductions, service demonstrations, and customer reviews.
* **Multiple Storage Providers:** The storage abstraction supports switching between or combining multiple storage providers for cost optimization, geographic distribution, or redundancy.
* **Image Processing:** Automatic image processing capabilities such as resizing, cropping, compression, and format conversion can be added to optimize storage usage and delivery performance.
* **Automatic Optimization:** AI-powered image and media optimization can be introduced to automatically enhance uploaded content quality while minimizing file size.
* **AI-Assisted Media Moderation:** Automated moderation of uploaded images and documents for inappropriate content can be integrated to reduce manual moderation effort.

These enhancements are not part of the MVP scope but are supported by the architectural decisions made during initial design.

## 11.9 File Storage Summary

The File Storage & Media Management layer provides secure, efficient, and scalable file handling for the Waselni platform:

* **Security:** Files are validated, access-controlled, and ownership-enforced. Malware scanning readiness and secure storage practices protect against malicious content.
* **Scalability:** The cloud-ready storage abstraction supports high volumes of files and large file sizes without application server impact.
* **Maintainability:** The centralized storage interface decouples business logic from storage technology, enabling provider changes without code modifications.
* **Cloud Readiness:** The architecture is designed for cloud-based object storage with CDN integration, global distribution, and high durability.
* **Data Consistency:** File metadata is stored in the database alongside business data, ensuring referential integrity and consistent querying capabilities.

# 12. External Integrations

## 12.1 Overview

External integrations connect the Waselni platform with third-party services that provide specialized capabilities outside the platform's core domain. These integrations handle communication delivery, location services, file storage, and future payment processing. The architecture isolates all external integrations behind well-defined interfaces in the infrastructure layer, ensuring that business logic remains independent of specific vendors and that third-party services can be replaced without affecting core platform functionality.

## 12.2 Integration Principles

All external integrations follow these architectural principles:

* **Loose Coupling:** Business logic never depends directly on external services. Integrations are accessed through interfaces defined in the application layer and implemented in the infrastructure layer.
* **Interface-Based Integration:** Each external service is represented by an interface that defines the contract. The infrastructure layer provides concrete implementations that can be swapped without changing business logic.
* **Vendor Independence:** No business logic or application code references specific vendor APIs, SDKs, or data formats. Vendor-specific code is confined to the infrastructure layer implementation.
* **Fault Isolation:** Failures in external services are isolated from core business logic. The platform degrades gracefully when an external service is unavailable, maintaining core functionality where possible.
* **Retry Readiness:** All external service calls implement retry logic with appropriate backoff strategies to handle transient failures without impacting the user experience.
* **Monitoring Readiness:** External service calls are instrumented with metrics, logging, and health checks to detect failures, measure performance, and enable proactive incident response.

## 12.3 Email Service Integration

The Email Service integration handles all outbound email communications from the platform. The integration is accessed through a notification interface that abstracts the specific email provider.

Responsibilities:

* **Account Verification:** Sending verification emails with unique confirmation links or codes for new user registrations.
* **Password Reset:** Delivering password reset emails with secure, time-limited reset links.
* **Booking Notifications:** Sending booking confirmation, reminder, and status update emails to customers and providers.
* **Administrative Communications:** Delivering platform announcements, policy updates, and other administrative messages to users.

The email integration supports templated email content, allowing the platform to maintain consistent branding across all communications. Email delivery status (sent, delivered, bounced, failed) is tracked for monitoring and troubleshooting.

## 12.4 SMS Service Integration

The SMS Service integration handles outbound SMS messages for verification and critical notifications. The integration is accessed through a notification interface that abstracts the specific SMS provider.

Responsibilities:

* **Phone Verification:** Sending One-Time Passwords (OTP) for phone number verification during registration and account recovery.
* **One-Time Passwords (OTP):** Delivering time-limited OTP codes for authentication and sensitive operations.
* **Critical Notifications:** Sending urgent notifications that require immediate user attention, such as security alerts or account status changes.

The SMS integration supports configurable message templates and sender identifiers. Delivery status is tracked for monitoring and compliance purposes.

## 12.5 Push Notification Integration

The Push Notification integration delivers real-time notifications to mobile devices through platform-specific push notification services. The integration is accessed through a notification interface that abstracts the specific push notification provider.

Responsibilities:

* **Booking Updates:** Notifying users of booking requests, acceptances, rejections, reminders, and status changes.
* **Messages:** Alerting users of new in-app messages from customers or providers.
* **Administrative Announcements:** Delivering platform-wide announcements and important updates.
* **User Preferences:** Respecting user notification preferences, ensuring that users only receive push notifications for events they have opted into.

The push notification integration supports targeting individual users, user segments, or all users. Notification delivery is tracked for monitoring and analytics.

## 12.6 Maps & Location Services

The Maps and Location Services integration provides geolocation capabilities for service discovery and provider configuration. The integration is accessed through a location service interface that abstracts the specific mapping provider.

Responsibilities:

* **Address Lookup:** Converting user-entered addresses into structured location data for service area configuration and search.
* **Location Selection:** Allowing users to select their location through an interactive map interface during search and profile setup.
* **Service Area Support:** Enabling providers to define their service coverage areas for accurate search results.
* **Distance Calculations (Future):** Supporting distance-based sorting and provider proximity features in future releases.

The location integration is designed to support provider switching without requiring changes to business logic or data storage.

## 12.7 File Storage Integration

The File Storage integration handles the persistence and retrieval of user-uploaded binary files. This integration is described in detail in Section 11 (File Storage & Media Management).

Key integration points include:

* **Storage Abstraction:** A unified storage interface in the infrastructure layer that abstracts the underlying file storage provider.
* **Upload Coordination:** The backend API receives uploaded files and coordinates their storage through the storage interface, registering metadata in the database.
* **Retrieval:** Files are retrieved by unique identifier through the storage interface, with access control enforced before delivery.
* **Metadata Synchronization:** File metadata (identifier, name, size, type, ownership) is stored in the database and synchronized with the storage layer for consistency.

## 12.8 Payment Integration (Future)

Payment processing is planned for a future phase and is outside the MVP scope. The architecture is designed to support payment integration when required.

Future payment integration readiness includes:

* **Payment Processing:** Integration with one or more payment gateways for processing customer-to-provider payments, including support for multiple payment methods.
* **Refund Support:** Handling full and partial refunds through the payment gateway, with appropriate validation and audit trails.
* **Transaction History:** Maintaining a complete record of all financial transactions for customer, provider, and administrative reference.
* **Financial Reconciliation:** Supporting reconciliation of platform transactions with payment gateway records for accounting and compliance purposes.

The payment integration will follow the same architectural principles as other external integrations: interface-based abstraction, vendor independence, fault isolation, and comprehensive monitoring.

## 12.9 Integration Reliability

External integrations are designed for reliability through the following strategies:

* **Timeouts:** Every external service call has a defined timeout to prevent hung requests from consuming resources indefinitely. Timeouts are configured per integration based on expected response times.
* **Retry Strategies:** Transient failures trigger automatic retries with exponential backoff and jitter to avoid overwhelming the external service. Retry counts and backoff parameters are configurable per integration.
* **Graceful Degradation:** When an external service is unavailable, the platform degrades gracefully. Non-critical features may be temporarily disabled, while core platform functionality continues to operate.
* **Logging:** All external service calls are logged with request details, response status, latency, and error information for troubleshooting and analysis.
* **Monitoring:** External integration health is monitored through metrics including success rates, latency percentiles, error rates, and availability. Alerts are configured for degradation or failure conditions.
* **Failure Isolation:** External service failures are contained within the integration layer. Circuit breaker patterns may be implemented to prevent cascading failures when an external service is degraded.

## 12.10 Future Integration Readiness

The integration architecture is designed to support future enhancements without requiring architectural changes:

* **Identity Verification Services:** Integration with third-party identity verification providers for enhanced provider verification and fraud prevention.
* **AI Services:** Integration with AI and machine learning services for intelligent provider matching, content moderation, and personalized recommendations.
* **Analytics Platforms:** Integration with business intelligence and analytics platforms for advanced reporting and data-driven decision making.
* **CRM Integrations:** Integration with customer relationship management platforms for sales and support workflows.
* **ERP Integrations:** Integration with enterprise resource planning systems for financial and operational data exchange.
* **Partner APIs:** Exposing platform capabilities through public APIs for third-party developers and business partners.

These enhancements are not part of the MVP scope but are supported by the architectural decisions made during initial design.

## 12.11 External Integrations Summary

The External Integrations layer connects the Waselni platform with essential third-party services while maintaining architectural integrity:

* **Vendor Independence:** All integrations are abstracted behind interfaces, enabling provider changes without business logic modifications.
* **Reliability:** Timeouts, retry strategies, graceful degradation, and monitoring ensure that external service failures do not cascade into platform outages.
* **Scalability:** The integration layer is designed to handle increasing volumes of external service calls as the platform grows.
* **Maintainability:** Vendor-specific code is confined to the infrastructure layer, keeping business logic clean and framework-independent.
* **Future Extensibility:** The integration architecture supports adding new external services and replacing existing providers without requiring architectural changes.

# 13. Notifications

## 13.1 Overview

The Notification subsystem keeps users informed about important events and activities across the Waselni platform. It manages the creation, coordination, and delivery of notifications across multiple channels including push notifications, email, and SMS. The subsystem respects user preferences for notification delivery while ensuring that critical security notifications are always delivered regardless of user settings. Notification delivery is coordinated by the Notification Service (described in Section 8.9) with actual channel delivery handled by infrastructure layer implementations.

## 13.2 Notification Types

The platform supports the following notification categories, each triggered by specific events:

* **Booking Notifications:** Alerts related to booking lifecycle events including new booking requests, booking accepted, booking rejected, booking reminder, booking rescheduled, and booking completed. These are the most frequent notifications on the platform.
* **Account Notifications:** Notifications related to account activities including registration confirmation, account verification, password reset, profile changes, and account status updates.
* **Messaging Notifications:** Alerts for new in-app messages from customers or providers, ensuring timely communication between platform users.
* **Administrative Notifications:** Platform-wide announcements, policy updates, feature releases, and other communications from platform administrators to users.
* **Security Notifications:** Critical alerts for security-related events including new login from an unrecognized device, password change confirmation, account suspension, and suspicious activity detection. These notifications cannot be disabled by users.
* **System Announcements:** Important operational notifications such as planned maintenance, service outages, and other system-level communications.

## 13.3 Delivery Channels

Notifications are delivered through the following channels, selected according to notification type, urgency, and user preferences:

* **Push Notifications:** Delivered to mobile devices through platform-specific push notification services. Push notifications are used for time-sensitive alerts including booking updates, new messages, and security notifications. Delivery requires the user to have the application installed and notification permissions granted.
* **Email:** Delivered through the email service provider for transactional communications including account verification, password reset, booking confirmations, and administrative announcements. Email provides a persistent record of important communications.
* **SMS:** Delivered through the SMS service provider for verification codes (OTP), critical security alerts, and urgent notifications that require immediate attention. SMS is used when push notification delivery cannot be confirmed.

Channel selection follows these rules:
* Security notifications are delivered through all available channels to ensure delivery.
* Time-sensitive notifications (booking updates, messages) prioritize push notifications.
* Transactional notifications (confirmations, receipts) prioritize email for record-keeping.
* Verification notifications (OTP) use SMS for speed and reliability.

## 13.4 Notification Workflow

The notification lifecycle follows a consistent workflow:

1. **Event Generation:** A platform event occurs (e.g., booking request submitted, message sent, account verified).
2. **Notification Creation:** The Notification Service creates a notification record with the relevant details including recipient, notification type, title, message content, and metadata.
3. **Channel Selection:** The system determines the appropriate delivery channels based on notification type, urgency, user preferences, and channel availability.
4. **Delivery Attempt:** The notification is submitted for delivery through the selected channels. Each channel delivery is handled independently.
5. **Delivery Status Tracking:** Delivery status (sent, delivered, failed, bounced) is tracked for each channel and each notification. Failed deliveries are logged for troubleshooting.
6. **Retry Where Applicable:** Transient delivery failures trigger automatic retries with appropriate backoff strategies. Permanent failures are logged and may trigger fallback to alternative channels.
7. **Notification History:** Delivered notifications are stored in the user's notification history for reference, with read/unread status tracking.

## 13.5 User Preferences

Users have control over their notification experience through configurable preferences:

* **Enable/Disable Notification Categories:** Users can enable or disable notification delivery for specific categories (e.g., booking notifications, marketing announcements) while security notifications remain mandatory and non-disablable.
* **Preferred Delivery Channels:** Users can specify their preferred delivery channel for each notification category where multiple channels are available.
* **Quiet Hours Readiness:** The architecture supports future implementation of quiet hours or do-not-disturb periods during which non-critical notifications are queued for delivery after the quiet period ends.
* **Language Awareness:** Notifications respect the user's preferred language setting, delivering content in the appropriate language where translations are available.

## 13.6 Reliability Principles

The notification subsystem is designed for reliable delivery through the following principles:

* **Retry Readiness:** Failed notification deliveries are retried automatically with exponential backoff to handle transient failures. Retry counts and intervals are configurable per channel and notification type.
* **Failure Isolation:** Delivery failures in one channel do not affect delivery through other channels. A notification can be delivered successfully through email even if push notification delivery fails.
* **Duplicate Prevention:** The system prevents duplicate notifications by tracking notification identifiers and delivery status. Users do not receive multiple identical notifications for the same event.
* **Delivery Monitoring:** Notification delivery success rates, latency, and failure patterns are monitored to detect issues with delivery channels and enable proactive troubleshooting.
* **Audit Logging:** All notification creation and delivery attempts are logged with timestamps, channels, delivery status, and error information for compliance and troubleshooting purposes.

## 13.7 Security Considerations

Notification handling follows security best practices to protect user information:

* **Sensitive Information Protection:** Notifications avoid including sensitive personal information (e.g., full passwords, financial details) in message content. Links in notifications use secure protocols and tokens.
* **Access Control:** Notification history is access-controlled. Users can view only their own notifications. Administrators can view platform-wide notification delivery status without accessing individual notification content.
* **Ownership Validation:** Notification read status updates and management operations validate that the requesting user owns the notification. Unauthorized access attempts are logged and rejected.
* **Secure Delivery:** Where supported, notification delivery channels use encrypted communication to protect notification content in transit.
* **Privacy Considerations:** User notification preferences and delivery channel selections are treated as private user data and are not exposed to other users or third parties.

## 13.8 Future Evolution

The notification subsystem is designed to support future enhancements:

* **In-App Notification Center:** A dedicated in-app notification center within the mobile application and admin dashboard will provide a unified view of all notifications with filtering, search, and bulk management capabilities.
* **Scheduled Notifications:** Support for scheduled and delayed notifications, allowing delivery at specific times or after configurable delays.
* **Intelligent Notification Prioritization:** Smart prioritization of notifications based on user behavior, recency of interaction, and event importance to reduce notification fatigue.
* **AI-Assisted Notification Personalization:** AI-powered personalization of notification content, timing, and channel selection based on individual user preferences and engagement patterns.

These enhancements are not part of the MVP scope but are supported by the architectural decisions made during initial design.

## 13.9 Notification Summary

The Notification subsystem provides reliable, secure, and user-configurable notification delivery across the Waselni platform:

* **Reliability:** Retry logic, failure isolation, duplicate prevention, and delivery monitoring ensure that important notifications reach users reliably.
* **Security:** Sensitive information protection, access control, ownership validation, and secure delivery protect notification content and user privacy.
* **User Experience:** Configurable preferences, category-based control, and multiple delivery channels give users control over their notification experience.
* **Scalability:** The notification architecture is designed to handle increasing notification volumes as the platform grows, with asynchronous processing and channel independence.
* **Future Readiness:** The architecture supports future enhancements including in-app notification centers, intelligent prioritization, and AI-powered personalization.

# 14. API Gateway

## 14.1 Overview

The API Gateway serves as the unified entry point for all client applications and future external integrations accessing the Waselni platform. During the MVP phase, the API Gateway responsibilities are handled by the backend application's API layer (described in Section 8.2), which provides request routing, authentication validation, authorization delegation, and response normalization. This section documents the API Gateway pattern that will be formalized as a dedicated component as the platform grows, while the principles described here apply to the current API layer implementation.

## 14.2 Core Responsibilities

The API Gateway (or the API layer serving this role) is responsible for the following core functions:

* **Request Routing:** Mapping incoming HTTP requests to the appropriate backend service or module based on the request path, HTTP method, and headers. Routing rules are defined centrally and can be updated without modifying individual services.
* **Authentication Validation:** Verifying JWT tokens on every protected request before forwarding to backend services. Unauthenticated requests are rejected at the gateway level, preventing unauthorized access to internal services.
* **Authorization Delegation:** Validating that the authenticated user has the required RBAC permissions for the requested operation. Authorization decisions are delegated to the backend services, with the gateway enforcing the initial permission check.
* **Request Validation:** Performing initial validation of request payloads, query parameters, and headers against defined schemas. Malformed requests are rejected before reaching backend services, reducing unnecessary processing.
* **Response Normalization:** Structuring API responses consistently with appropriate HTTP status codes, standardized error formats, and pagination metadata. All responses follow a consistent contract regardless of the backend service that processed the request.
* **API Version Awareness:** Detecting the requested API version from the request and ensuring the request is processed by the correct version of the backend logic. This enables backward-compatible API evolution.

## 14.3 Request Processing Flow

The request processing lifecycle follows this sequence:

1. **Client Request:** A client application sends an HTTP request to the API Gateway endpoint.
2. **Authentication:** The gateway extracts and validates the JWT token from the Authorization header. If the token is missing, expired, or invalid, the request is rejected with an appropriate error response.
3. **Authorization:** The gateway performs an initial RBAC permission check based on the requested endpoint and HTTP method. If the user lacks the required role, the request is rejected.
4. **Validation:** Request payload, query parameters, and headers are validated against the expected schema. Invalid requests are rejected with clear error messages identifying the validation failure.
5. **Routing:** The validated request is routed to the appropriate backend service or module based on the endpoint configuration.
6. **Backend Processing:** The backend service executes the business logic, interacting with the database and external integrations as needed.
7. **Response:** The backend service returns a response, which the gateway normalizes into the standard API response format with appropriate HTTP status code and headers.
8. **Error Handling:** If any step in the flow fails, the gateway catches the error and returns a consistent error response with an appropriate status code, error code, and user-friendly message. Internal error details are logged for troubleshooting but are not exposed in the response.

## 14.4 API Versioning Strategy

The API versioning strategy ensures backward compatibility and controlled evolution of the API contract:

* **Version Awareness:** The API Gateway is aware of the active API versions and routes requests to the appropriate backend logic based on the version identifier in the request.
* **Backward Compatibility:** New API versions maintain backward compatibility with existing clients whenever possible. Breaking changes are introduced only when necessary and are clearly communicated in advance.
* **Controlled Deprecation:** When an API version is deprecated, a defined migration period allows clients to transition to the new version. During this period, the deprecated version continues to function with appropriate deprecation warnings in responses.
* **Future API Evolution:** The versioning strategy supports introducing new endpoints, modifying existing endpoints, and deprecating outdated functionality without disrupting active clients. The API Gateway manages the complexity of supporting multiple versions simultaneously.

## 14.5 Rate Limiting Readiness

The API Gateway architecture supports rate limiting to protect backend services from abuse and ensure fair resource allocation:

* **Abuse Prevention:** Rate limiting prevents individual clients or IP addresses from overwhelming the platform with excessive requests, protecting against accidental or intentional abuse.
* **Fair Usage:** Rate limits ensure that platform resources are distributed fairly across all clients, preventing a single client from degrading the experience for others.
* **Future Configurable Limits:** Rate limit thresholds will be configurable per endpoint, per client type, and per user role, allowing fine-grained control over resource allocation.
* **Administrative Override Readiness:** The architecture supports administrative overrides for legitimate use cases that require higher rate limits, such as bulk operations or integration testing.

## 14.6 Error Handling Principles

All errors flowing through the API Gateway follow consistent principles:

* **Consistent Responses:** Every error response follows the same structure, including an HTTP status code, a machine-readable error code, a human-readable message, and optional details for validation errors.
* **Standard Error Model:** A standard error model defines the structure and semantics of all error responses, ensuring that client applications can handle errors predictably regardless of which backend service generated the error.
* **Correlation Readiness:** Each request receives a unique correlation identifier that is included in error responses and logged server-side, enabling efficient troubleshooting by correlating client-reported errors with server logs.
* **Client-Friendly Messages:** Error messages are written for client application developers and end-users, avoiding internal technical details, stack traces, or system internals that could aid attackers.
* **Internal Error Logging:** Detailed error information including stack traces, request context, and system state is logged server-side for troubleshooting, without exposing sensitive information in the response.

## 14.7 Security Considerations

The API Gateway enforces security at the entry point of the platform:

* **Secure Entry Point:** The API Gateway is the only publicly accessible endpoint for backend services. All internal services are reachable only through the gateway, reducing the attack surface.
* **Token Validation:** Every protected request undergoes JWT token validation at the gateway level. Invalid, expired, or tampered tokens are rejected before reaching backend services.
* **Request Filtering:** The gateway filters requests based on allowed HTTP methods, headers, content types, and request sizes. Requests that do not conform to expected patterns are rejected.
* **Protection Against Malformed Requests:** The gateway validates request structure and content before forwarding to backend services, protecting against injection attacks, malformed payloads, and unexpected input.
* **Audit Readiness:** All requests passing through the gateway are logged with sufficient context for security auditing, including source IP, authenticated user, requested endpoint, HTTP method, and response status.

## 14.8 Future Gateway Evolution

The API Gateway pattern is designed to evolve into a dedicated component as the platform grows:

* **Dedicated API Gateway:** As the platform scales and the number of services increases, a dedicated API Gateway component (e.g., a reverse proxy or API management solution) can be introduced to offload routing, authentication, rate limiting, and other cross-cutting concerns from the application code.
* **Load Balancing:** A dedicated gateway can distribute incoming requests across multiple backend instances, improving availability and scalability through horizontal scaling.
* **Request Caching:** Frequently accessed read endpoints can be cached at the gateway level, reducing load on backend services and improving response times for clients.
* **Traffic Shaping:** The gateway can implement traffic shaping policies to prioritize critical requests, throttle non-essential traffic, and maintain platform stability during peak load.
* **Service Discovery:** In a distributed architecture, the gateway can integrate with service discovery to dynamically route requests to available service instances without hardcoded endpoint configuration.

These evolutions are not part of the MVP scope but are supported by the architectural decisions made during initial design.

## 14.9 API Gateway Summary

The API Gateway provides a unified, secure, and consistent entry point for all client applications accessing the Waselni platform:

* **Unified Access:** All client applications and future external integrations access the platform through a single, consistent API entry point, simplifying client development and platform management.
* **Security:** Authentication validation, authorization checks, request filtering, and token validation at the gateway level protect backend services from unauthorized and malicious requests.
* **Scalability:** The gateway architecture supports future evolution into a dedicated component with load balancing, caching, and traffic shaping capabilities.
* **Maintainability:** Centralized routing, versioning, and error handling reduce duplication across services and simplify API management.
* **Future Readiness:** The gateway pattern supports the platform's evolution from a modular monolith to a distributed architecture without requiring changes to client applications.

# 15. Security Architecture

## 15.1 Overview

The Security Architecture defines the principles, controls, and practices that protect the Waselni platform, its users, data, and business operations from security threats. Security is embedded into every architectural layer — from authentication and authorization (Section 10) through API security (Section 14), data protection (Section 9), file storage security (Section 11), and external integration security (Section 12). This section consolidates the security-related aspects documented throughout this architecture and defines the overarching security framework that governs the platform.

## 15.2 Security Principles

The following security principles guide all architectural and implementation decisions for the Waselni platform:

* **Defense in Depth:** Security is implemented at multiple layers — network, application, data, and physical — so that a failure in one layer is compensated by controls in other layers. No single security control is relied upon exclusively.
* **Least Privilege:** Every user, service, and system component is granted the minimum permissions required to perform its function. No entity receives unnecessary access rights, limiting the potential impact of compromised accounts or vulnerabilities.
* **Secure by Default:** Systems and components are configured securely by default. Security controls are enabled unless explicitly disabled with documented justification. Default configurations prioritize security over convenience.
* **Separation of Duties:** Privileged operations require multiple independent actors. Administrative actions are logged and reviewed. No single individual has unchecked control over critical platform functions.
* **Principle of Minimal Exposure:** Only necessary services, ports, endpoints, and data are exposed. Internal services are not directly accessible from external networks. Publicly accessible surfaces are minimized and hardened.
* **Continuous Monitoring Readiness:** Security events are logged, monitored, and analyzed to detect threats, respond to incidents, and improve security posture over time.

## 15.3 Identity & Access Security

Identity and access security controls protect user accounts and enforce appropriate access to platform resources:

* **JWT-Based Authentication:** All authenticated requests use JWT access tokens issued after successful credential verification. Tokens contain user identity, role, and permission claims that are validated on every protected request.
* **Refresh Token Security:** Refresh tokens are long-lived credentials that can be revoked individually. They are stored securely on the client and transmitted only during token refresh operations. Refresh token rotation limits the window of vulnerability if a token is compromised.
* **RBAC Enforcement:** Role-Based Access Control is enforced at the API layer before any business logic executes. Each endpoint specifies the minimum role required, and requests from users without the required permissions are rejected.
* **Resource Ownership Validation:** In addition to role-based permissions, resource ownership is validated for operations that modify or access user-specific data. Users can only access resources they own unless elevated permissions apply.
* **Administrative Privilege Controls:** Administrative accounts have elevated permissions that are logged and monitored. Multi-Factor Authentication (MFA) readiness is built into the architecture for administrative accounts, providing an additional layer of security for privileged operations.
* **MFA Readiness for Administrative Accounts:** The architecture supports Multi-Factor Authentication for administrative accounts, adding a second verification factor beyond password authentication to protect against credential compromise.

## 15.4 API Security

API security controls protect the platform's API endpoints from unauthorized access and malicious requests:

* **HTTPS/TLS Requirement:** All API communication is encrypted using TLS, protecting data in transit from interception and tampering. HTTP requests are redirected to HTTPS or rejected.
* **Token Validation:** Every protected API request undergoes JWT token validation. Tokens are checked for validity, expiration, and signature integrity. Invalid tokens are rejected before any processing occurs.
* **Input Validation:** All request payloads, query parameters, and path parameters are validated against defined schemas. Malformed, unexpected, or malicious input is rejected with appropriate error responses.
* **Request Size Limits Readiness:** The architecture supports configurable request size limits to prevent resource exhaustion through oversized payloads. Limits are defined per endpoint based on expected request characteristics.
* **Rate Limiting Readiness:** Rate limiting controls protect APIs from abuse and ensure fair resource allocation. Limits are configurable per endpoint, client, and user role.
* **Protection Against Malformed Requests:** The API layer validates request structure, HTTP methods, headers, and content types before processing. Requests that do not conform to expected patterns are rejected, protecting against injection attacks and malformed payloads.

## 15.5 Data Protection

Data protection controls safeguard platform data throughout its lifecycle:

* **Encryption in Transit:** All data transmitted between client applications and the backend, between backend services and the database, and between the platform and external integrations is encrypted using TLS. No sensitive data is transmitted over unencrypted channels.
* **Encryption at Rest:** Sensitive data stored in the database and file storage is encrypted at rest, protecting against unauthorized access to physical storage media. Encryption keys are managed securely.
* **Sensitive Data Handling:** Sensitive information such as passwords, authentication tokens, and personal data is handled according to security best practices. Passwords are hashed, not stored in plain text. Tokens are transmitted only through secure channels.
* **Secret Management:** JWT signing keys, database credentials, API keys for external services, and other secrets are stored securely using environment-based configuration or a secrets management service. Secrets are never hardcoded in source code, configuration files, or version control.
* **Database Access Restrictions:** Database access is restricted to authorized backend services only. Client applications never connect directly to the database. Database credentials are scoped to the minimum permissions required for each service.
* **Backup Protection:** Database backups are encrypted and stored securely. Access to backup data is restricted to authorized administrators. Backup restoration procedures include security validation steps.

## 15.6 File & Media Security

File and media security controls protect user-uploaded content from abuse and unauthorized access, as detailed in Section 11 (File Storage & Media Management):

* **File Type Validation:** Uploaded files are validated against a configurable list of allowed file types. Files with unexpected or potentially dangerous types are rejected.
* **File Size Limits:** Maximum file sizes are defined per media type and enforced at both client and server levels to prevent storage exhaustion and denial-of-service through oversized uploads.
* **Malware Scanning Readiness:** The architecture supports integration with malware scanning services to inspect uploaded files before they are made accessible to other users. Infected files are quarantined or rejected.
* **Secure File Access:** File access is authenticated and authorized. Users can only access files they own or files that are publicly associated with visible platform content. Direct file access without authentication is prevented.
* **Signed Access Readiness:** The architecture supports generating time-limited, signed URLs for secure file access, preventing unauthorized sharing and limiting the window of exposure for sensitive files.
* **Orphaned File Cleanup:** Files that are no longer referenced by any active database record are identified and scheduled for secure deletion, preventing accumulation of potentially sensitive data.

## 15.7 Audit & Security Logging

Comprehensive audit logging provides visibility into security-relevant events across the platform:

* **Authentication Events:** Successful and failed login attempts, token refresh operations, and logout events are logged with timestamp, user identifier, source IP, and device information.
* **Authorization Failures:** Attempts to access resources without the required permissions are logged, including the requested resource, attempted action, and user identity. Repeated authorization failures may trigger security alerts.
* **Administrative Actions:** All actions performed by administrators and moderators are logged, including user management operations, provider verification decisions, content moderation actions, and system configuration changes.
* **Sensitive Data Access:** Access to sensitive data and privileged operations is logged with sufficient context for security auditing and incident investigation.
* **Immutable Audit Log Principles:** Audit logs are protected from unauthorized modification. Log entries cannot be altered or deleted by regular users or administrators. Log integrity is maintained for compliance and forensic purposes.
* **Correlation Readiness:** Log entries include correlation identifiers that enable linking related events across different services and components, supporting efficient incident investigation and troubleshooting.

## 15.8 Threat Mitigation

The architecture includes mitigations for common security threats:

* **Credential Attacks:** Rate limiting on authentication endpoints, account lockout after repeated failed attempts, and secure password hashing protect against brute-force and credential stuffing attacks.
* **Unauthorized Access:** JWT token validation, RBAC enforcement, and resource ownership checks at multiple layers prevent unauthorized access to platform resources and data.
* **Injection Attacks:** Input validation, parameterized database queries through Prisma ORM, and output encoding protect against SQL injection, NoSQL injection, and cross-site scripting attacks.
* **Cross-Site Request Forgery Readiness:** The architecture supports anti-CSRF measures for state-changing operations, particularly for web-based administrative interfaces.
* **Abuse and Denial-of-Service Readiness:** Rate limiting, request size limits, and connection throttling protect against abuse and denial-of-service attacks. The architecture supports scaling to absorb traffic spikes.
* **File Upload Abuse:** File type validation, size limits, and malware scanning readiness prevent malicious file uploads from compromising the platform or affecting other users.

## 15.9 Incident Response Readiness

The architecture supports security incident detection, response, and recovery:

* **Security Event Detection:** Security-relevant events are detected through logging, monitoring, and alerting mechanisms. Anomalous patterns such as repeated authentication failures, unusual access patterns, and administrative privilege changes trigger alerts.
* **Alerting Readiness:** The architecture supports integration with alerting systems to notify security and operations teams of potential security incidents in real time.
* **Log Retention Readiness:** Security logs are retained according to applicable business and legal requirements, supporting retrospective analysis and forensic investigation.
* **Investigation Support:** Correlation identifiers, detailed log context, and audit trails enable security teams to investigate incidents efficiently, trace attacker actions, and determine the scope of impact.
* **Recovery Coordination:** Documented recovery procedures, backup restoration capabilities, and system rebuild automation support coordinated recovery after a security incident.
* **Post-Incident Review Readiness:** The architecture supports post-incident review by maintaining comprehensive audit trails and system state records that enable root cause analysis and security improvement planning.

## 15.10 Future Security Evolution

The security architecture is designed to support future enhancements:

* **Web Application Firewall (WAF):** A WAF can be introduced to provide additional protection against web application attacks at the network edge, filtering malicious traffic before it reaches the application.
* **Advanced Threat Detection:** Machine learning-based threat detection can be integrated to identify sophisticated attacks, anomalous behavior, and zero-day threats that signature-based detection may miss.
* **Security Information and Event Management (SIEM):** A SIEM system can aggregate and correlate security events from multiple sources, providing centralized security monitoring, alerting, and compliance reporting.
* **Automated Security Scanning:** Automated vulnerability scanning, dependency scanning, and penetration testing can be integrated into the CI/CD pipeline to identify security issues before deployment.
* **Compliance Certifications:** The architecture supports future compliance certifications (e.g., ISO 27001, SOC 2) by maintaining comprehensive audit trails, access controls, and security documentation.

These enhancements are not part of the MVP scope but are supported by the architectural decisions made during initial design.

## 15.11 Security Architecture Summary

The Security Architecture provides comprehensive protection for the Waselni platform through multiple layers of defense:

* **Identity Security:** JWT-based authentication, RBAC enforcement, resource ownership validation, and MFA readiness protect user identities and control access to platform resources.
* **API Security:** TLS encryption, token validation, input validation, rate limiting, and request filtering protect the API layer from unauthorized access and malicious requests.
* **Data Protection:** Encryption in transit and at rest, secure secret management, database access restrictions, and backup protection safeguard platform data throughout its lifecycle.
* **Monitoring:** Comprehensive audit logging, security event detection, and alerting readiness enable continuous security monitoring and rapid incident response.
* **Incident Readiness:** Documented recovery procedures, log retention, investigation support, and post-incident review capabilities support effective incident management.
* **Future Scalability:** The security architecture supports future enhancements including WAF, advanced threat detection, SIEM integration, automated security scanning, and compliance certifications.

# 16. Scalability Strategy

## 16.1 Overview

The Scalability Strategy defines how the Waselni platform will handle growth in users, providers, bookings, and data volume over time. The strategy follows a phased approach: vertical scaling during the MVP phase, horizontal scaling as demand increases, and eventual service decomposition for independent scaling of high-traffic components. This approach ensures that the platform can grow from thousands to millions of users without requiring a complete architectural rewrite.

## 16.2 MVP Phase — Vertical Scaling

During the initial launch and growth phase, the modular monolith is scaled vertically:

* **Application Server Scaling:** The backend application runs on a single server instance that can be upgraded with more CPU, memory, and storage as load increases. This approach minimizes operational complexity during the early stages.
* **Database Scaling:** The PostgreSQL database is scaled vertically by upgrading to larger instances with more CPU, memory, and I/O capacity. Connection pooling optimizes database resource utilization.
* **Stateless Application Design:** The backend application is designed to be stateless, storing session and state information in tokens and the database rather than in-memory. This design enables future horizontal scaling without application changes.
* **Resource Monitoring:** Resource utilization (CPU, memory, disk I/O, network) is continuously monitored to identify when vertical scaling limits are approaching and horizontal scaling should be initiated.

## 16.3 Horizontal Scaling Phase

When vertical scaling reaches its limits, the platform transitions to horizontal scaling:

* **Application Instance Scaling:** Multiple instances of the backend application are deployed behind a load balancer. The stateless application design allows any instance to handle any request, enabling linear scaling.
* **Database Read Replicas:** Read replicas are introduced to offload read queries from the primary database instance, improving read performance and freeing primary database resources for write operations.
* **Caching Layer:** Frequently accessed data (service categories, provider summaries, search results) is cached to reduce database load and improve response times. The caching layer is introduced before read replicas if read traffic is the primary bottleneck.
* **Background Processing:** Resource-intensive and non-real-time operations (notification delivery, email sending, data aggregation) are moved to background job queues, preventing them from impacting API response times.

## 16.4 Service Decomposition Phase

As the platform continues to grow, individual modules can be extracted into independent services:

* **Extraction Candidates:** High-traffic modules (Search, Messaging, Notifications) and modules with different scaling characteristics (File Storage, Background Processing) are the primary candidates for early extraction.
* **Extraction Process:** Each module is extracted by creating a new service that exposes its own API, moving its data into its own database or schema, and updating the monolith to call the new service through its API. The modular boundaries defined in Section 6 serve as the extraction boundaries.
* **API Gateway Introduction:** A dedicated API Gateway is introduced to route traffic between the monolith and extracted services, managing the complexity of a distributed architecture.
* **Incremental Migration:** Services are extracted one at a time, with each extraction validated before proceeding to the next. The monolith continues to function during the transition period.

## 16.5 Database Scalability

Database scalability follows a phased approach aligned with overall platform growth:

* **Phase 1 — Vertical Scaling:** Single PostgreSQL instance scaled vertically with connection pooling and query optimization.
* **Phase 2 — Read Replicas:** Read replicas introduced to distribute read traffic, with the application layer routing read queries to replicas and write queries to the primary.
* **Phase 3 — Partitioning:** Large tables (bookings, messages, notifications) are partitioned by date or region to improve query performance and manageability.
* **Phase 4 — Sharding:** If data volume exceeds the capacity of a single database, sharding distributes data across multiple database instances based on a sharding key (e.g., region or tenant).

## 16.6 Caching Strategy

Caching is introduced to improve performance and reduce database load:

* **Cache Readiness:** The architecture identifies frequently accessed read data that will benefit from caching, including service categories, provider summaries, and search results.
* **Cache Invalidation:** Cache invalidation strategies are designed to ensure data consistency. Time-based expiration is used for data that changes infrequently, while event-based invalidation is used for data that must reflect changes immediately.
* **Cache Layers:** Caching can be implemented at multiple levels: application-level caching for frequently accessed data, database query caching for repeated queries, and CDN caching for static assets and public content.

## 16.7 Scalability Principles

The following principles guide all scalability decisions:

* **Stateless Services:** Backend services are designed to be stateless, enabling horizontal scaling without session affinity requirements.
* **Asynchronous Processing:** Non-real-time operations are processed asynchronously through background job queues, preventing them from impacting synchronous API performance.
* **Database Optimization:** Queries are optimized with proper indexing, pagination, and query planning before scaling infrastructure. Optimization is always attempted before scaling.
* **Monitor Before Scaling:** Scaling decisions are based on monitored metrics (response times, resource utilization, throughput) rather than assumptions. Capacity planning uses historical trends to predict future needs.
* **Cost-Effective Scaling:** The most cost-effective scaling option is chosen at each phase. Vertical scaling is preferred during early stages, with horizontal scaling introduced only when vertical scaling becomes cost-prohibitive.

## 16.8 Scalability Summary

The Scalability Strategy ensures that the Waselni platform can grow from MVP to enterprise scale:

* **Phased Approach:** Vertical scaling for MVP, horizontal scaling for growth, and service decomposition for scale. Each phase builds on the previous without requiring rewrites.
* **Stateless Design:** Backend services are stateless, enabling flexible deployment and scaling options.
* **Database Evolution:** The database scales from a single instance through read replicas, partitioning, and sharding as data volume grows.
* **Caching:** Caching is introduced strategically to improve performance and reduce database load.
* **Cost Effectiveness:** Scaling decisions balance performance requirements with infrastructure costs, choosing the most appropriate option at each phase.

# 17. Availability & Reliability

## 17.1 Overview

Availability and Reliability ensure that the Waselni platform remains operational and accessible to users when needed. The architecture is designed to achieve a target availability of 99.9% or higher, with graceful degradation during failures and automated recovery procedures. These principles apply across all layers of the platform, from the application and database to external integrations and infrastructure.

## 17.2 Availability Target

The platform targets the following availability levels:

* **Target Availability:** 99.9% uptime, corresponding to approximately 8.76 hours of downtime per year. This target applies to the core platform functionality including API availability, booking operations, and user authentication.
* **Measurement:** Availability is measured as the percentage of time that the platform's core API endpoints are accessible and responding correctly. Planned maintenance windows are excluded from availability calculations when properly announced.
* **Planned Maintenance:** Maintenance activities that may affect availability are scheduled during low-traffic periods and announced in advance. Maintenance windows are minimized through automated deployment and rollback procedures.

## 17.3 Reliability Principles

The following principles guide reliability design:

* **Graceful Degradation:** When a component or external service fails, the platform degrades gracefully rather than failing completely. Non-critical features may be temporarily disabled while core functionality continues to operate.
* **Redundancy:** Critical components are designed with redundancy to eliminate single points of failure. The database supports failover, the application can run multiple instances, and external integrations have fallback mechanisms where feasible.
* **Automated Recovery:** Common failure scenarios have automated recovery procedures. The platform detects failures and initiates recovery without manual intervention where possible.
* **Failure Isolation:** Failures are contained within the affected component or service. A failure in one module or external integration does not cascade to other parts of the system.
* **Observability:** System health is continuously monitored through health checks, metrics, and logging. Degradation is detected before it becomes a failure, enabling proactive intervention.

## 17.4 Application Reliability

Application-level reliability is achieved through the following measures:

* **Health Checks:** The backend application exposes health check endpoints that verify the availability of critical dependencies including the database, external integrations, and background processing queues. Health checks are used by load balancers and monitoring systems.
* **Graceful Shutdown:** The application handles shutdown signals gracefully, completing in-flight requests before terminating and rejecting new requests during the shutdown period.
* **Error Handling:** Consistent error handling patterns ensure that unexpected errors are caught, logged, and returned as user-friendly error responses rather than causing application crashes.
* **Automatic Restart:** The application is configured to restart automatically after unexpected failures, minimizing downtime and restoring service without manual intervention.

## 17.5 Database Reliability

Database reliability is achieved through the following measures:

* **Automated Backups:** The database is backed up automatically on a defined schedule. Backups are stored in a separate location from the primary database to protect against site-level failures.
* **Point-in-Time Recovery:** The database supports point-in-time recovery, allowing restoration to any point within the backup retention period. This capability protects against data corruption and accidental data loss.
* **Connection Pooling:** Database connections are managed through a connection pool, preventing connection exhaustion and ensuring efficient use of database resources.
* **Failover Readiness:** The database architecture supports automated failover to a standby instance in the event of a primary instance failure, minimizing downtime during database-level failures.

## 17.6 External Integration Reliability

External integration reliability is achieved through the strategies documented in Section 12.9:

* **Timeouts:** Every external service call has a defined timeout to prevent hung requests from consuming resources indefinitely.
* **Retry Strategies:** Transient failures trigger automatic retries with exponential backoff and jitter.
* **Graceful Degradation:** When an external service is unavailable, the platform degrades gracefully. Non-critical features may be temporarily disabled while core functionality continues.
* **Failure Isolation:** External service failures are contained within the integration layer, preventing cascading failures.

## 17.7 Monitoring & Alerting

Availability and reliability are maintained through continuous monitoring:

* **Health Monitoring:** All critical services are monitored through health checks that verify availability and correct behavior. Health check failures trigger automated recovery procedures and alerts.
* **Performance Monitoring:** Response times, error rates, and throughput are monitored to detect degradation before it becomes a failure. Performance trends are analyzed to identify potential issues.
* **Alerting:** Alerts are configured for conditions that require attention, including service unavailability, high error rates, performance degradation, and resource exhaustion. Alerts are routed to the appropriate response team.
* **Incident Response:** Documented incident response procedures define the steps for detecting, responding to, and recovering from incidents. Post-incident reviews identify root causes and preventive measures.

## 17.8 Availability & Reliability Summary

The Availability and Reliability strategy ensures that the Waselni platform meets its uptime targets and provides a consistent user experience:

* **Availability Target:** 99.9% uptime for core platform functionality, with planned maintenance windows excluded from calculations.
* **Reliability Principles:** Graceful degradation, redundancy, automated recovery, failure isolation, and observability guide all reliability design decisions.
* **Application Reliability:** Health checks, graceful shutdown, error handling, and automatic restart ensure application-level reliability.
* **Database Reliability:** Automated backups, point-in-time recovery, connection pooling, and failover readiness protect data and maintain database availability.
* **Monitoring:** Continuous health monitoring, performance monitoring, and alerting enable proactive detection and response to issues.

# 18. Logging & Monitoring

## 18.1 Overview

Logging and Monitoring provide visibility into the health, performance, and behavior of the Waselni platform. Comprehensive logging captures application events, errors, and operational data, while monitoring provides real-time insights into system health and performance trends. Together, they enable proactive issue detection, efficient troubleshooting, and data-driven capacity planning.

## 18.2 Logging Strategy

The logging strategy ensures that sufficient information is captured for troubleshooting, security auditing, and operational analysis:

* **Structured Logging:** All logs use a structured format (e.g., JSON) that includes consistent fields such as timestamp, severity level, service name, correlation ID, and message. Structured logs enable efficient searching, filtering, and analysis.
* **Log Levels:** Logs are categorized by severity level: DEBUG (detailed diagnostic information), INFO (normal operational events), WARN (potential issues that do not prevent operation), ERROR (failed operations that may require attention), and CRITICAL (system-level failures requiring immediate response).
* **Centralized Aggregation:** Logs from all services and components are aggregated in a centralized logging system, enabling cross-service correlation and analysis. Log aggregation is essential for troubleshooting in a distributed architecture.
* **Log Retention:** Logs are retained according to their value for troubleshooting, security auditing, and compliance. Operational logs are retained for a defined period, while security audit logs are retained for a longer period as required by applicable regulations.
* **Sensitive Data Protection:** Logs never contain sensitive information such as passwords, authentication tokens, personal data, or financial details. Log data is sanitized before storage to protect user privacy and prevent data exposure.

## 18.3 Application Monitoring

Application monitoring provides real-time visibility into the health and performance of the backend application:

* **Health Checks:** The application exposes health check endpoints that verify the availability of critical dependencies. Health checks are used by load balancers, orchestration platforms, and monitoring systems to determine service health.
* **Performance Metrics:** Key performance metrics including API response times, request throughput, error rates, and database query performance are collected and monitored. Performance trends are analyzed to detect degradation.
* **Resource Utilization:** CPU, memory, disk I/O, and network utilization are monitored to identify resource constraints and inform capacity planning.
* **Business Metrics:** Business-level metrics including user registrations, booking volumes, search queries, and notification deliveries are tracked to monitor platform health from a business perspective.

## 18.4 Infrastructure Monitoring

Infrastructure monitoring provides visibility into the underlying systems that support the platform:

* **Server Monitoring:** CPU, memory, disk, and network metrics are collected from all servers and instances. Threshold-based alerts notify operations teams of resource exhaustion or abnormal behavior.
* **Database Monitoring:** Database performance metrics including query execution times, connection counts, replication lag, and storage utilization are monitored. Slow queries are identified and flagged for optimization.
* **External Service Monitoring:** The health and performance of external integrations (email, SMS, push notifications, file storage, location services) are monitored. Degradation or failures in external services trigger alerts.
* **Availability Monitoring:** End-to-end availability checks verify that the platform is accessible and responding correctly from external networks. Availability monitoring detects network-level and infrastructure-level issues.

## 18.5 Alerting Strategy

Alerts ensure that the operations team is notified of issues that require attention:

* **Alert Severity Levels:** Alerts are categorized by severity: CRITICAL (service outage or data loss requiring immediate response), HIGH (significant degradation requiring prompt attention), MEDIUM (potential issue requiring investigation), and LOW (informational alert requiring no immediate action).
* **Alert Routing:** Alerts are routed to the appropriate response team based on severity and type. Critical alerts may trigger automated response procedures in addition to notifying the operations team.
* **Alert Fatigue Prevention:** Alert thresholds are configured to minimize false positives and alert fatigue. Alerts are reviewed regularly and adjusted based on operational experience.
* **Escalation:** Unacknowledged critical alerts escalate to additional team members after a defined period, ensuring that issues are addressed even if the primary responder is unavailable.

## 18.6 Audit Logging

Audit logging captures security-relevant events for compliance and forensic analysis, as detailed in Section 15.7:

* **Authentication Events:** Login attempts, token refreshes, and logout events are logged with user identity, timestamp, and source information.
* **Authorization Failures:** Attempted access to resources without required permissions is logged for security monitoring.
* **Administrative Actions:** All actions performed by administrators and moderators are logged with full context.
* **Data Changes:** Modifications to sensitive data and configuration changes are logged with before and after values where applicable.

## 18.7 Logging & Monitoring Summary

The Logging and Monitoring infrastructure provides comprehensive visibility into the Waselni platform:

* **Structured Logging:** Consistent, structured logs across all services enable efficient troubleshooting and analysis.
* **Application Monitoring:** Health checks, performance metrics, and business metrics provide real-time visibility into application health.
* **Infrastructure Monitoring:** Server, database, and external service monitoring ensure infrastructure-level visibility.
* **Alerting:** Severity-based alerts with routing and escalation ensure that issues are addressed promptly.
* **Audit Logging:** Security-relevant events are captured for compliance, security monitoring, and forensic analysis.

# 19. Deployment Architecture

## 19.1 Overview

The Deployment Architecture defines how the Waselni platform is built, tested, deployed, and operated across different environments. The architecture follows cloud-ready principles with containerized applications, automated CI/CD pipelines, and environment-based configuration. This approach ensures consistent deployments across development, staging, and production environments while enabling rapid iteration and reliable releases.

## 19.2 Containerization

The platform uses Docker for application containerization:

* **Consistent Environments:** Docker containers ensure that the application runs consistently across development, staging, and production environments, eliminating environment-specific issues.
* **Lightweight Packaging:** Each service is packaged as a lightweight container that includes the application code, runtime, dependencies, and configuration. Containers are built once and deployed to any environment.
* **Image Registry:** Container images are stored in a container registry and versioned using semantic versioning or commit-based tags. Each build produces a uniquely identifiable image.
* **Multi-Stage Builds:** Docker multi-stage builds are used to minimize image size by separating build-time dependencies from runtime dependencies.

## 19.3 CI/CD Pipeline

Continuous Integration and Continuous Deployment are automated through GitHub Actions:

* **Continuous Integration:** Every code change triggers an automated CI pipeline that runs linting, unit tests, integration tests, and builds the application. The pipeline fails if any step fails, preventing broken code from reaching production.
* **Automated Testing:** The CI pipeline runs unit tests, integration tests, and end-to-end tests to validate code changes. Test results are reported and coverage metrics are tracked.
* **Continuous Deployment:** Changes that pass all CI checks are automatically deployed to the staging environment for validation. Production deployments may be automated or triggered manually after staging validation.
* **Deployment Strategies:** The architecture supports rolling deployments to minimize downtime during updates. Rollback procedures are defined and tested to enable rapid recovery from failed deployments.

## 19.4 Environment Strategy

The platform uses multiple environments to support the development lifecycle:

* **Development Environment:** Used by developers for local development and testing. Each developer can run the full platform locally using Docker Compose.
* **Staging Environment:** A production-like environment used for integration testing, performance testing, and pre-release validation. The staging environment mirrors the production configuration as closely as possible.
* **Production Environment:** The live environment serving end-users. Production access is restricted, and deployments follow defined change management procedures.
* **Environment Parity:** Environments are kept as similar as possible to reduce environment-specific issues. Configuration differences are managed through environment variables, not code changes.

## 19.5 Configuration Management

Application configuration is managed through environment-based configuration:

* **Environment Variables:** Configuration values that differ between environments (database URLs, API keys, feature flags) are set through environment variables, not hardcoded in the application code.
* **Secrets Management:** Sensitive configuration values (database passwords, API keys, JWT signing keys) are stored securely using a secrets management solution. Secrets are never stored in source code or configuration files.
* **Feature Flags:** Feature flags enable gradual rollout of new features, A/B testing, and the ability to disable features without deploying code changes. Feature flags are managed through configuration.

## 19.6 Deployment Architecture Summary

The Deployment Architecture ensures reliable, consistent, and automated deployment of the Waselni platform:

* **Containerization:** Docker containers provide consistent environments and lightweight packaging for all services.
* **CI/CD Pipeline:** Automated build, test, and deployment pipelines through GitHub Actions ensure rapid and reliable releases.
* **Environment Strategy:** Development, staging, and production environments support the full development lifecycle with environment parity.
* **Configuration Management:** Environment-based configuration and secrets management ensure secure and flexible configuration across environments.

# 20. Disaster Recovery

## 20.1 Overview

The Disaster Recovery strategy defines how the Waselni platform recovers from significant failures that affect availability, data integrity, or operational capability. The strategy covers data backup and restoration, service recovery procedures, and the principles that guide recovery planning. The goal is to minimize data loss and service downtime in the event of a disaster while ensuring that recovery procedures are documented, tested, and maintainable.

## 20.2 Recovery Objectives

The disaster recovery strategy is guided by the following objectives:

* **Recovery Point Objective (RPO):** The maximum acceptable data loss in the event of a disaster. The target RPO is defined based on business requirements and is achieved through automated backup frequency.
* **Recovery Time Objective (RTO):** The maximum acceptable time to restore service after a disaster. The target RTO is defined based on business requirements and is achieved through documented recovery procedures and automated restoration where possible.
* **Data Integrity:** Recovered data must be consistent and complete. Recovery procedures include data validation steps to verify integrity before restoring service.

## 20.3 Backup Strategy

Automated backups protect platform data against loss:

* **Database Backups:** The PostgreSQL database is backed up automatically on a defined schedule. Full backups are performed periodically, with incremental backups between full backups to minimize data loss.
* **Backup Storage:** Backups are stored in a separate location from the primary database to protect against site-level failures. Backup storage is geographically separated where possible.
* **Backup Verification:** Backups are periodically tested by restoring to a non-production environment and verifying data integrity. Backup verification ensures that backups are usable when needed.
* **Configuration Backups:** Application configuration, infrastructure configuration, and secrets are backed up alongside database backups to enable full system restoration.

## 20.4 Recovery Procedures

Documented recovery procedures enable efficient restoration of service:

* **Database Restoration:** Procedures for restoring the database from backups, including point-in-time recovery to any point within the retention period. Restoration steps are documented and tested.
* **Application Restoration:** Procedures for redeploying the application from container images, including configuration restoration and service startup verification.
* **Full System Restoration:** Procedures for restoring the entire platform from scratch, including infrastructure provisioning, application deployment, database restoration, and data validation.
* **Recovery Testing:** Recovery procedures are tested periodically to verify their effectiveness and to ensure that the operations team is familiar with the recovery process.

## 20.5 Disaster Recovery Principles

The following principles guide disaster recovery planning:

* **Automation:** Recovery procedures are automated where possible to reduce recovery time and minimize human error. Manual steps are documented and practiced.
* **Documentation:** All recovery procedures are documented and maintained alongside the system architecture. Documentation is reviewed and updated when the system changes.
* **Testing:** Recovery procedures are tested regularly to verify their effectiveness and to identify improvements. Test results are documented and action items are tracked.
* **Separation:** Backup data and recovery infrastructure are separated from the primary production environment to protect against site-level failures.
* **Communication:** Incident communication procedures define how stakeholders are notified during a disaster and how recovery progress is communicated.

## 20.6 Disaster Recovery Summary

The Disaster Recovery strategy ensures that the Waselni platform can recover from significant failures:

* **Recovery Objectives:** RPO and RTO targets guide backup frequency and recovery procedure design.
* **Backup Strategy:** Automated database backups with periodic verification ensure that recoverable data is available.
* **Recovery Procedures:** Documented and tested procedures for database, application, and full system restoration enable efficient recovery.
* **Principles:** Automation, documentation, testing, separation, and communication guide disaster recovery planning and execution.

# 21. Technology Decisions

## 21.1 Overview

This section summarizes the key technology decisions made for the Waselni platform. These decisions are documented in detail in the Architecture Decision Records (ADRs) maintained in `docs/architecture/ARCHITECTURE_DECISIONS.md`. The table below provides a quick reference to the selected technologies and their primary rationale.

## 21.2 Technology Summary

| Technology Area | Decision | ADR | Primary Rationale |
|----------------|----------|-----|-------------------|
| Architecture Style | Modular Monolith | ADR-001 | Rapid MVP development, simplified deployment, future microservices extraction |
| Design Pattern | Clean Architecture | ADR-001 | Separation of concerns, framework independence, testability |
| Documentation Model | C4 Model | ADR-001 | Hierarchical architecture visualization, clear communication |
| API Style | REST | ADR-001 | Universal compatibility, simplicity, well-established ecosystem |
| Database | PostgreSQL | ADR-001, ADR-003 | Relational integrity, mature feature set, cloud-ready |
| Authentication | JWT | ADR-001, ADR-004 | Stateless authentication, scalable, standard-based |
| Authorization | RBAC | ADR-001, ADR-004 | Role-based permission model, least privilege enforcement |
| Deployment Strategy | Cloud Ready | ADR-001, ADR-005 | Containerized, environment-based configuration, CI/CD |
| Scalability Strategy | Modular First, Microservices Later | ADR-001 | Incremental growth path, no premature distribution |
| Mobile Application | Flutter | ADR-002 | Cross-platform, single codebase, strong type safety |
| Admin Dashboard | Next.js | ADR-002 | React-based, server-side rendering, excellent developer experience |
| Programming Language | TypeScript | ADR-002 | Type safety, shared language across frontend and backend |
| Backend Framework | NestJS | ADR-002 | Modular architecture, TypeScript support, enterprise-ready |
| Containerization | Docker | ADR-002, ADR-005 | Consistent environments, lightweight packaging |
| CI/CD | GitHub Actions | ADR-002, ADR-005 | Integrated with repository, extensive ecosystem |
| ORM | Prisma | ADR-003 | Type-safe queries, schema management, migration support |
| Migration Strategy | Prisma Migrations | ADR-003 | Version-controlled, reversible, type-safe |
| Primary Key Strategy | UUID | ADR-003 | Distributed-friendly, security (no enumeration) |
| Timestamp Strategy | UTC | ADR-003 | Consistency across time zones, standard practice |
| Soft Delete Policy | Enabled where appropriate | ADR-003 | Data recovery, audit trail, compliance |
| Access Token | JWT | ADR-004 | Stateless, self-contained, standard |
| Refresh Token | Long-lived, revocable | ADR-004 | Secure session management, revocation capability |
| Password Security | Secure hashing | ADR-004 | Industry-standard credential protection |
| Account Verification | Email + Phone (OTP) | ADR-004 | Multi-channel verification, security |
| MFA | Ready for administrative accounts | ADR-004 | Enhanced security for privileged access |
| Infrastructure | Cloud-ready, Docker | ADR-005 | Scalability, managed services, reliability |
| Logging | Centralized, structured | ADR-005 | Troubleshooting, monitoring, compliance |
| Health Checks | Application-level | ADR-005 | Service availability monitoring |
| Backups | Automated, verified | ADR-005 | Data protection, disaster recovery |

## 21.3 Technology Decision Principles

Technology decisions follow these principles:

* **Approved Technologies Only:** All technologies listed in this section are approved through the ADR process documented in `docs/architecture/ARCHITECTURE_DECISIONS.md`. No unapproved technologies are introduced.
* **Vendor Independence:** Where possible, technology decisions favor open standards and vendor-neutral approaches over proprietary solutions. Vendor-specific dependencies are isolated behind abstraction layers.
* **Ecosystem Compatibility:** Selected technologies are chosen for their compatibility with the broader technology ecosystem, ensuring that the platform can integrate with a wide range of tools and services.
* **Community and Support:** Technologies with active communities, comprehensive documentation, and reliable support are preferred over niche or experimental options.

# 22. Future Architecture

## 22.1 Overview

This section outlines the long-term architectural vision for the Waselni platform beyond the MVP. These capabilities are intentionally excluded from Version 1.0 but are supported by the architectural decisions made during initial design. The modular monolith, Clean Architecture layering, and interface-based integrations ensure that the platform can evolve into these future states without requiring fundamental rewrites.

## 22.2 Microservices Evolution

As the platform grows, the modular monolith can evolve into a distributed microservices architecture:

* **Service Extraction:** Individual modules are extracted into independent services as described in Section 16.4. High-traffic modules and modules with different scaling requirements are extracted first.
* **API Gateway:** A dedicated API Gateway manages routing, authentication, rate limiting, and cross-cutting concerns across the distributed services.
* **Service Discovery:** Services register with a service discovery mechanism, enabling dynamic routing and load balancing without hardcoded endpoint configuration.
* **Event-Driven Communication:** Asynchronous, event-driven communication is introduced for operations that do not require immediate consistency, reducing coupling between services.

## 22.3 Advanced Caching & CDN

Caching and content delivery capabilities are enhanced as the platform scales:

* **Distributed Caching:** A distributed caching layer (e.g., Redis) is introduced for frequently accessed data, session storage, and rate limiting counters.
* **CDN Integration:** A Content Delivery Network is integrated for efficient global distribution of static assets, service images, and public content.
* **API Caching:** Frequently accessed read endpoints are cached at the API Gateway or CDN level, reducing load on backend services and improving response times for global users.

## 22.4 AI & Machine Learning

AI and machine learning capabilities are introduced in future phases:

* **Intelligent Provider Matching:** AI-powered matching of customers with the most suitable service providers based on service requirements, location, availability, ratings, and historical preferences.
* **Smart Search:** Semantic search capabilities that understand user intent and deliver more relevant results than keyword-based search.
* **Personalized Recommendations:** Personalized service and provider recommendations based on user behavior, booking history, and preferences.
* **AI Moderation Assistance:** AI-assisted content moderation to detect inappropriate content, spam, and fraudulent activity with higher accuracy and lower manual effort.
* **Predictive Analytics:** Demand forecasting, capacity planning, and business intelligence powered by machine learning models.

## 22.5 Advanced Financial Features

Financial capabilities are introduced in future phases:

* **Online Payments:** Integration with payment gateways for processing customer-to-provider payments, including support for multiple payment methods and currencies.
* **Digital Wallets:** Platform-managed digital wallets for customers and providers, enabling balance management, quick payments, and refunds.
* **Subscription Marketplace:** Subscription-based services where customers pay recurring fees for ongoing access to specific providers or service categories.
* **Commission Management:** Automated commission calculation, collection, and reconciliation for platform revenue.
* **Invoicing & Receipts:** Automated invoice generation and receipt delivery for completed transactions.

## 22.6 Multi-Region & Multi-Tenant

The architecture supports future expansion into multiple regions and tenant models:

* **Multi-Region Deployment:** Deployment to multiple geographic regions for reduced latency, data residency compliance, and disaster recovery.
* **Multi-Language Support:** Full localization support for additional languages beyond Arabic and English, with localized content, interfaces, and search.
* **Multi-Currency Support:** Support for multiple currencies with automatic conversion, localized pricing, and currency-specific payment methods.
* **Multi-Tenant Architecture:** Support for enterprise tenants with isolated data, custom configurations, and tenant-specific branding.

## 22.7 Future Architecture Summary

The Future Architecture vision ensures that the Waselni platform can evolve to meet growing demands and new opportunities:

* **Microservices Evolution:** The modular monolith can evolve into a distributed architecture through incremental service extraction.
* **Advanced Caching:** Distributed caching and CDN integration improve performance and global reach.
* **AI & Machine Learning:** Intelligent features enhance user experience, provider matching, and platform operations.
* **Financial Features:** Online payments, digital wallets, and subscription capabilities enable new business models.
* **Global Expansion:** Multi-region, multi-language, and multi-currency support enable expansion into new markets.

# 23. Architecture Summary

## 23.1 Overview

This section provides a comprehensive summary of the Waselni System Architecture. The architecture is designed to support a mobile-first digital marketplace that connects customers with trusted service providers across all industries. The architectural decisions documented in this SAD and the supporting ADRs establish the foundation for a scalable, maintainable, secure, and cloud-ready platform.

## 23.2 Architecture Foundation

The Waselni platform is built on the following architectural foundation:

* **Architecture Style:** Modular Monolith with Clean Architecture, enabling rapid MVP development while preparing for future microservices extraction.
* **Design Pattern:** Clean Architecture with strict separation of concerns across domain, application, infrastructure, and presentation layers.
* **Documentation Model:** C4 Model for hierarchical architecture visualization and communication.
* **API Style:** RESTful API design with consistent contracts, versioning, and backward compatibility.
* **Deployment:** Cloud-ready, containerized deployment with automated CI/CD pipelines.

## 23.3 Core Components

The platform consists of the following core components:

* **Client Applications:** A Flutter mobile application serving customers and service providers, and a Next.js administration dashboard for platform operators.
* **Backend Application:** A NestJS modular monolith implementing Clean Architecture with eight business services: User, Service Catalog, Provider, Booking, Messaging, Review, Notification, and Administration.
* **Database:** PostgreSQL relational database managed through Prisma ORM with UUID primary keys, UTC timestamps, and soft delete support.
* **External Integrations:** Email, SMS, push notification, file storage, and location services accessed through interface-based abstractions.

## 23.4 Key Architectural Decisions

The following key decisions shape the architecture:

| Decision | Selection | Rationale |
|----------|-----------|-----------|
| Architecture Style | Modular Monolith | MVP speed, future scalability |
| Design Pattern | Clean Architecture | Maintainability, testability |
| Programming Language | TypeScript | Type safety, shared language |
| Backend Framework | NestJS | Modular, enterprise-ready |
| Mobile Framework | Flutter | Cross-platform, single codebase |
| Database | PostgreSQL | Relational, mature, cloud-ready |
| ORM | Prisma | Type-safe, migration support |
| Authentication | JWT + Refresh Tokens | Stateless, scalable |
| Authorization | RBAC | Consistent, least privilege |
| Containerization | Docker | Consistent environments |
| CI/CD | GitHub Actions | Integrated, automated |

## 23.5 Quality Attributes

The architecture delivers the following quality attributes:

* **Scalability:** Phased scaling from vertical (MVP) through horizontal (growth) to service decomposition (scale), with stateless services and database evolution supporting each phase.
* **Maintainability:** Clean Architecture separation of concerns, modular design, and comprehensive documentation ensure that the codebase remains maintainable as it grows.
* **Security:** Defense in depth with JWT authentication, RBAC authorization, encryption in transit and at rest, input validation, rate limiting, and comprehensive audit logging.
* **Reliability:** 99.9% availability target, graceful degradation, automated recovery, health monitoring, and documented disaster recovery procedures.
* **Testability:** Domain logic testable in isolation, automated testing at unit, integration, and end-to-end levels, and CI/CD quality gates.
* **Developer Experience:** Clear project structure, comprehensive documentation, consistent development workflow, and automated pipelines.

## 23.6 Architecture Governance

The architecture is governed through the following practices:

* **Architecture Decision Records:** All significant architectural decisions are documented as ADRs in `docs/architecture/ARCHITECTURE_DECISIONS.md` with clear rationale and consequences.
* **Documentation Maintenance:** The System Architecture Document is updated when architectural changes occur. Documentation is maintained alongside the code it describes.
* **Code Reviews:** Architecture consistency is enforced through code reviews and automated checks. Deviations from established principles require documented justification.
* **Regular Reviews:** Regular architecture reviews identify technical debt, improvement opportunities, and ensure that the architecture continues to meet platform requirements.

## 23.7 Future Outlook

The architecture is designed to support the platform's evolution through the following phases:

* **MVP Phase:** Modular monolith with core marketplace functionality, serving initial users and validating the business model.
* **Growth Phase:** Horizontal scaling, caching, read replicas, and background processing to support increasing user and transaction volumes.
* **Scale Phase:** Service decomposition, dedicated API Gateway, distributed caching, and advanced monitoring for enterprise-scale operations.
* **Innovation Phase:** AI-powered features, online payments, multi-region deployment, and new business models enabled by the modular architecture.

## 23.8 Document Status

**Document Name:** System Architecture Document (SAD)

**Project:** Waselni Platform

**Version:** 1.0

**Status:** Approved

**Related Documents:**

* `docs/product/03_Product_Requirements.md` — Product Requirements Document
* `docs/architecture/ARCHITECTURE_DECISIONS.md` — Architecture Decision Records
* `docs/architecture/GLOSSARY.md` — Architecture Glossary
* `docs/architecture/SYSTEM_CONSTRAINTS.md` — System Constraints

---

**End of System Architecture Document**
