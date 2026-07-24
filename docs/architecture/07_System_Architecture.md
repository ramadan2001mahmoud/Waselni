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

# 15. Security Architecture

# 16. Scalability Strategy

# 17. Availability & Reliability

# 18. Logging & Monitoring

# 19. Deployment Architecture

# 20. Disaster Recovery

# 21. Technology Decisions

# 22. Future Architecture

# 23. Architecture Summary