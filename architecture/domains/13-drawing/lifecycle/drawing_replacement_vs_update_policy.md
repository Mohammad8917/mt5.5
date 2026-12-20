<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0313
FILE_NAME: drawing_replacement_vs_update_policy.md
FILE_PATH: architecture/domains/13-drawing/lifecycle/drawing_replacement_vs_update_policy.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 13-drawing
SUBDOMAIN: lifecycle
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the decision criteria for choosing an in-place drawing update versus creating a replacement drawing revision/object.
SCOPE: Update-versus-replace criteria, identity continuity, revision lineage implications, and preservation constraints.
OUT_OF_SCOPE: Concrete update/removal proposal schemas, reconciliation algorithm, and chart object mutation.
OWNER: 13-drawing
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: 13-drawing managed identity, ownership evidence, validity state, revision lineage, anchors/style/type contracts, and 08-chart current chart state only.
FORBIDDEN_DEPENDENCIES: Market-analysis algorithms, order execution, direct terminal input implementation, and unverified ownership assumptions.
DEPENDENCY_DIRECTION: Chooses update versus replacement semantics from verified current drawing state and desired state; proposal and interaction layers consume the decision.
UPSTREAM_DEPENDENCIES: 13-drawing managed identity/ownership/validity/revision/anchor/style; 08-chart current chart state.
DOWNSTREAM_CONSUMERS: 13-drawing update/replacement/removal proposals and revision lineage; 05-interaction execution; 15-persistence.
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
DATA_OWNERSHIP: 13-drawing owns only the UPDATE-versus-REPLACE decision criteria, decision outcome, and the evidence/reason record supporting that choice. Managed identity and revision lineage are owned by their respective contracts; ownership/validity/chart facts remain source-contract owned; execution authorization and chart mutation are owned by 14-safety and 05-interaction.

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

# Drawing Update-versus-Replacement Policy

## 1. Responsibility

This policy decides whether a desired drawing change is an in-place update of the same managed drawing or a replacement with a new managed identity. It does not create the proposal or mutate the chart.

## 2. Preconditions

The current drawing must be SYSTEM_MANAGED_VERIFIED, uniquely correlated, current, and bound to the exact chart/terminal generation. UNKNOWN, CONFLICTED, or USER_OWNED_VERIFIED objects cannot be updated or replaced by the system.

## 3. In-place update

Choose UPDATE only when:
- the drawing type and native-object semantics remain compatible;
- the logical object identity can be preserved and uniquely verified;
- the desired change can be applied without losing required anchors/properties;
- current revision and ownership evidence are valid;
- the 08-chart mapping supports the required new anchors.

The update creates a new revision under the same managed drawing ID.

## 4. Replacement

Choose REPLACE only when the drawing type/native-object semantics change or the existing object cannot be safely transformed in place, and the old object is positively system-managed.

Replacement creates a new managed drawing ID linked to the old one. The new object must be created and postcondition-verified before the old object is proposed for removal. If new creation fails or is UNKNOWN, the old object remains untouched.

## 5. Prohibited behavior

- No replacement to bypass unknown ownership.
- No delete-and-recreate shortcut for an ordinary update.
- No removal of the old object before the replacement is verified.
- No silent change to identity, anchors, or style.
- No replacement decision based only on visual similarity or object title.

## 6. Output

The policy returns UPDATE, REPLACE, or BLOCKED with the exact current/desired drawing references, reason, ownership/validity evidence, and rulebook/policy version.

## 7. Dependency direction

verified current state + desired state + ownership/validity/revision → update-vs-replace decision → proposal/lifecycle workflows

The policy does not depend on interaction execution or authorization implementation.

## 8. Required verification

Test compatible in-place update, incompatible type replacement, unverified ownership block, create-before-remove ordering, failed replacement preservation, and revision lineage.

