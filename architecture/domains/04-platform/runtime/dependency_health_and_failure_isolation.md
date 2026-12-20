<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0089
FILE_NAME: dependency_health_and_failure_isolation.md
FILE_PATH: architecture/domains/04-platform/runtime/dependency_health_and_failure_isolation.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: runtime
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines platform runtime health observation and isolation requirements for infrastructure dependencies used by the process.
SCOPE: Dependency liveness/health fact model, isolation boundaries, unhealthy dependency reporting, and containment requirements for platform services.
OUT_OF_SCOPE: Application readiness aggregation, domain-specific health probes, process restart policy, and event delivery retry mechanics.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Platform health/watchdog contracts, dependency interface identities, failure/cancellation contracts, and application health reporting interface only.
FORBIDDEN_DEPENDENCIES: Declaring product capability readiness, overriding safety gates, implementing domain probes, and direct application workflow orchestration.
DEPENDENCY_DIRECTION: Platform reports infrastructure dependency health and isolates platform failures; 16-application aggregates component health and determines application readiness.
UPSTREAM_DEPENDENCIES: Platform watchdog/liveness; dependency public interfaces; timeout/cancellation and worker lifecycle contracts.
DOWNSTREAM_CONSUMERS: 16-application health/readiness and degraded-mode coordination, platform process supervision, and diagnostics.
PUBLIC_INTERFACES: TBD
INTERNAL_INTERFACES: TBD
CIRCULAR_DEPENDENCIES: FORBIDDEN

INPUTS: TBD — typed contract required where applicable.
OUTPUTS: TBD — typed contract required where applicable.
PRECONDITIONS: TBD
POSTCONDITIONS: TBD
ERROR_CONTRACT: TBD
FAILURE_BEHAVIOR: TBD
VALIDATION_RULES: TBD
DATA_OWNERSHIP: 04-platform owns platform dependency health facts and isolation mechanics. 16-application owns aggregate health/readiness; domain owners own component-specific health semantics.

INVARIANTS: TBD
TYPE_SAFETY: REQUIRED
IMMUTABILITY: Define according to owned data.
CONCURRENCY_SAFETY: Define if applicable.
THREAD_SAFETY: Define if applicable.
RESOURCE_MANAGEMENT: Define if applicable.
SECURITY_REQUIREMENTS: TBD
PRIVACY_REQUIREMENTS: TBD
LOGGING_POLICY: TBD
OBSERVABILITY: TBD
PERFORMANCE_REQUIREMENTS: TBD
RELIABILITY_REQUIREMENTS: TBD

TEST_REQUIREMENTS: TBD — must be defined before implementation.
UNIT_TESTS: TBD
INTEGRATION_TESTS: TBD
CONTRACT_TESTS: TBD
REGRESSION_TESTS: TBD
NEGATIVE_TESTS: TBD
EDGE_CASE_TESTS: TBD
ACCEPTANCE_CRITERIA: TBD — objectively verifiable.
VERIFICATION_EVIDENCE: NOT_YET_AVAILABLE
INDEPENDENT_VERIFICATION: PENDING

SUPPORTED_PLATFORMS: TBD
DEPENDENCY_COMPATIBILITY: TBD
API_STABILITY: TBD
BACKWARD_COMPATIBILITY: TBD
BREAKING_CHANGE_POLICY: TBD
DEPRECATION_POLICY: TBD
MIGRATION_REQUIREMENTS: TBD
LIFECYCLE_STATUS: SPECIFICATION_PENDING

REQUIREMENT_IDS: TBD
CONTRACT_IDS: TBD
ADR_IDS: TBD
TEST_IDS: TBD
RISK_IDS: TBD
RELATED_FILES: TBD
REFERENCES: TBD
ARCHITECTURE_APPROVAL: PENDING
CODE_REVIEW_STATUS: PENDING
LAST_REVIEWED: NOT_YET_REVIEWED
REVIEWER: PENDING
-->

# Platform Dependency Health and Failure-Isolation Contract

## 1. Responsibility and boundary

This contract defines health observation and containment requirements for infrastructure dependencies used by platform runtime components. It does not aggregate product/application readiness, implement domain-specific probes, or choose business degraded-mode behavior.

## 2. Dependency identity and health evidence

Each monitored dependency is identified by its public interface/service identity and generation, owner, required capability, probe method, probe deadline, and freshness policy.

Health evidence distinguishes:
- AVAILABLE: required capability is verified and current;
- DEGRADED: dependency responds but a declared capability/quality constraint is not met;
- UNAVAILABLE: failure is verified;
- UNKNOWN: probe, identity, or freshness cannot establish the state;
- NOT_REQUIRED: the consuming capability does not require this dependency for the current declared scope.

NOT_REQUIRED requires an explicit capability/scope decision; it MUST NOT be inferred from probe failure.

## 3. Probe and isolation rules

Probes MUST be bounded, side-effect-free, and limited to the public dependency contract. A probe MUST NOT mutate domain state, submit terminal input, place orders, or create persistent business records.

Failure isolation prevents one dependency's timeout/exception from blocking unrelated platform services. Isolation may use bounded concurrency, cancellation, and explicit circuit state; the policy does not prescribe a specific library or backend.

## 4. Degraded dependency behavior

A dependency failure is reported to 16-application with the exact dependency identity, capability impact, evidence freshness, and reason. Application owns aggregate readiness and degraded-mode decisions.

A platform component MUST stop or degrade only the capabilities that require the unavailable dependency, provided doing so preserves safety and isolation. If dependency impact is unknown, dependent operations remain BLOCKED/UNKNOWN.

## 5. Failure behavior

Probe timeout, invalid identity, stale health evidence, exception, or contradictory signals produce UNKNOWN or UNAVAILABLE as supported by evidence. No dependency is marked AVAILABLE merely because no exception was raised.

## 6. Dependency direction

Public dependency identity + watchdog/liveness + timeout/cancellation + worker lifecycle → platform dependency health/isolation facts → 16-application health/readiness and process supervision consumers.

The platform health contract does not depend on application readiness aggregation.

## 7. Required verification

Test healthy/degraded/unavailable/unknown states, stale probes, probe side-effect prevention, timeout isolation, dependency generation change, unrelated-service continuity, and no false application-readiness claim.
