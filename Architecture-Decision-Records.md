---

# 🧱 **Architecture Decision Records**

---

## **ADR-001: Choice of Framework – Ruby on Rails**

**Date:** 2025-10-08
**Status:** Accepted

**Context:**
The project required a rapid web application framework with strong MVC support, built-in authentication options, and seamless integration with testing and CI/CD tools.

**Decision:**
Use **Ruby on Rails** as the primary web framework.

**Rationale:**

* Built-in MVC structure enforces separation of concerns.
* Includes ActiveRecord ORM for clean database abstraction.
* Compatible with Devise, RSpec, and Cucumber.
* Convention-over-configuration accelerates development.

**Consequences:**

* Faster development and maintainability.
* Less flexibility for future microservice expansion.

---

## **ADR-002: Database Selection – SQLite for Dev/Test, PostgreSQL for Production**

**Date:** 2025-10-08
**Status:** Accepted

**Context:**
Different environments required balancing simplicity and scalability.

**Decision:**
Use **SQLite3** for development/testing and **PostgreSQL** for production.

**Rationale:**

* SQLite3 is lightweight, ideal for local testing and CI.
* PostgreSQL offers better concurrency, indexing, and Heroku support.

**Consequences:**

* Easy local setup.
* Requires migration testing for PostgreSQL deployment.

---

## **ADR-003: Authentication via Devise**

**Date:** 2025-10-08
**Status:** Accepted

**Context:**
The platform required secure user authentication and password management.

**Decision:**
Integrate **Devise** for authentication, password recovery, and session control.

**Rationale:**

* Provides battle-tested authentication logic.
* Handles validations, encryption, and mailer integration.
* Reduces custom implementation risks.

**Consequences:**

* Adds a dependency requiring regular version updates.

---

## **ADR-004: CI/CD Pipeline with GitHub Actions**

**Date:** 2025-10-08
**Status:** Accepted

**Context:**
Continuous integration was necessary to automate testing and maintain code quality.

**Decision:**
Implement a **multi-job GitHub Actions pipeline** with sequential RSpec → Cucumber → Coverage jobs.

**Rationale:**

* Automates test execution and deployment.
* Job separation simplifies debugging and reporting.
* SimpleCov integration provides transparent coverage reporting.

**Consequences:**

* Slightly longer runtime, but clearer test accountability.

---

## **ADR-005: Notification System via Observer Pattern**

**Date:** 2025-10-29
**Status:** Accepted

**Context:**
Users should receive in-app notifications for actions like joins, approvals, and updates.

**Decision:**
Implement an **Observer pattern** using model callbacks to trigger notifications.

**Rationale:**

* Decouples notification logic from main models.
* Scales easily across Projects and TeachingOffers.

**Consequences:**

* Requires careful callback testing to avoid redundancy.

---

## **ADR-006: Email Delivery using SendGrid**

**Date:** 2025-10-23
**Status:** Accepted

**Context:**
The application needed reliable transactional email delivery for account and project events.

**Decision:**
Use **SendGrid** as the mail delivery service through Rails ActionMailer.

**Rationale:**

* Trusted provider with free developer tier.
* Easy Heroku integration.
* Supports secure API key authentication.

**Consequences:**

* Requires environment variable configuration.
* Sandbox mode for dev/test environments.

---

## **ADR-007: Polymorphic Relationships for Memberships and Notifications**

**Date:** 2025-10-23
**Status:** Accepted

**Context:**
Both Memberships and Notifications need to reference multiple entities like Projects or TeachingOffers.

**Decision:**
Implement **polymorphic associations** for `Membership` (`memberable_type`) and `Notification` (`notifiable_type`).

**Rationale:**

* Reduces schema duplication and simplifies associations.
* Promotes extensibility for future entities.

**Consequences:**

* More complex queries and validation logic.
* Requires consistent naming conventions.

---

## **ADR-008: Testing Frameworks — RSpec, Cucumber, SimpleCov**

**Date:** 2025-10-08
**Status:** Accepted

**Context:**
Comprehensive test coverage is essential for CI/CD and team collaboration.

**Decision:**
Adopt **RSpec** for unit/integration tests, **Cucumber** for feature tests, and **SimpleCov** for code coverage tracking.

**Rationale:**

* Enables both BDD and TDD workflows.
* Seamless CI integration and clear coverage metrics.

**Consequences:**

* Longer test suite runtime.
* Requires coverage merging for combined reporting.

