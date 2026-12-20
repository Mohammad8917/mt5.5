<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0080
FILE_NAME: windows_installer_boundary.md
FILE_PATH: architecture/domains/04-platform/packaging/windows_installer_boundary.md
FILE_VERSION: 0.1.0
FILE_TYPE: Markdown
DOMAIN: 04-platform
SUBDOMAIN: packaging
SPECIFICATION_VERSION: 1.0.0
STATUS: RESPONSIBILITY_DEFINED_PENDING_INDEPENDENT_REVIEW
CONTENT_SPECIFICATION_STATUS: HEADER_SCOPE_DEFINED
PYTHON_COMPATIBILITY: Python 3.13 through the latest stable Python release; Python 3.12 is not supported.
MT5_COMPATIBILITY: TBD

SINGLE_RESPONSIBILITY: MANDATORY
RESPONSIBILITY_COUNT: EXACTLY_ONE
PRIMARY_RESPONSIBILITY: Defines the security, privilege, and responsibility boundary of the Windows installation, upgrade, and uninstall process.
SCOPE: Installer-owned filesystem/service/shortcut actions, privilege elevation limits, upgrade/uninstall cleanup scope, and application handoff.
OUT_OF_SCOPE: Installed directory layout, application runtime lifecycle, package build/signing pipeline, and application data schema.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows application layout, Windows OS support policy, section 09 packaging/release requirements, and approved platform security contracts only.
FORBIDDEN_DEPENDENCIES: Installer execution of application business workflows, deletion of user data outside approved policy, embedding secrets, and silently elevating privileges.
DEPENDENCY_DIRECTION: Installer implements only approved installation operations and hands off to the installed application; runtime and persistence own their respective data/lifecycle.
UPSTREAM_DEPENDENCIES: Windows application layout; Windows OS support policy; CI/package/release requirements; 14-safety security constraints.
DOWNSTREAM_CONSUMERS: Packaging implementation, upgrade/uninstall validation, and installed application bootstrap.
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
DATA_OWNERSHIP: 04-platform owns installer boundary and privilege constraints. Packaging pipeline owns artifact creation/signing; application owns runtime; persistence owns user data lifecycle.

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

# Windows Installer Security and Responsibility Boundary

## 1. Responsibility

This contract constrains installer-owned installation, upgrade, and uninstall actions. It does not define the directory layout, build/sign artifacts, execute application workflows, or manage runtime/user-data lifecycle.

## 2. Allowed installer operations

The installer may:
- validate package identity, version, architecture, and declared installation scope;
- create or update installer-owned files under the approved INSTALL_ROOT;
- create explicitly declared shortcuts and uninstall registration;
- apply only the minimum filesystem permissions required by the approved layout;
- run a declared, bounded, reversible migration prerequisite when the release manifest explicitly requires it;
- record an installation/upgrade/uninstall result and hand off to the application bootstrap.

Every action MUST be enumerated in the package manifest and constrained to the approved installation scope and roots. Undeclared side effects are prohibited.

## 3. Privilege and trust boundary

Per-user installation MUST NOT request administrative elevation. Machine-wide installation may request elevation only when the selected scope requires it, with an explicit user-visible prompt and least-privilege execution. Silent privilege escalation, privilege persistence, and elevation for application runtime tasks are prohibited.

Package identity and integrity MUST be checked against the approved release manifest before modifying the target installation. A digital-signature claim is permitted only when the release-signing policy and trust chain have been approved and verification evidence is available. If required package trust cannot be established, installation MUST stop without modifying the existing installation.

The installer MUST NOT contain credentials, broker secrets, API tokens, or private signing keys.

## 4. Upgrade and rollback

Upgrade MUST identify the installed version and validate compatibility before replacing program files. It MUST stage new files separately, verify the staged package, and preserve the last known-good installation until the replacement is ready.

A failed upgrade MUST leave either the prior known-good version usable or the installation in an explicit recoverable state. It MUST NOT report success after a partial file replacement or failed migration.

Data/schema migration belongs to the approved persistence/application migration workflow. The installer may invoke only an explicitly declared migration entrypoint; it MUST NOT interpret or directly rewrite domain records.

## 5. Uninstall boundary

Uninstall removes only files and registrations owned by the installer and enumerated by the installed manifest. It MUST preserve CONFIG_ROOT, DATA_ROOT, evidence, logs, and backups by default.

Removal of user data requires a separate explicit user choice, exact scope disclosure, and authorization through the approved retention/deletion policy. An uninstall flag or package script MUST NOT bypass legal hold, retention, privacy, or evidence-preservation constraints.

The installer MUST NOT delete MetaTrader 5 terminal files, broker data, unrelated user files, or arbitrary directories.

## 6. Application handoff

After successful installation, the installer may launch the application bootstrap only as an explicit, declared handoff. The application owns runtime initialization, terminal discovery, authentication, analysis, and shutdown. Installer completion is not proof that the application is healthy or ready.

## 7. Failure behavior and audit

Return explicit outcomes for validation failure, trust failure, insufficient privilege, path conflict, migration failure, rollback failure, partial uninstall, and successful completion. Record package/version identity, selected scope, target roots, actions, result, and diagnostic references without recording secrets.

On uncertainty, stop before destructive action. Never claim successful installation, upgrade, or uninstall when the resulting filesystem state is unknown.

## 8. Dependency direction

Approved release manifest + Windows application layout + OS/security capabilities → installer action boundary → installed application bootstrap.

The installer does not own application runtime or persisted user data.

## 9. Required verification

Test untrusted/mismatched package, invalid manifest, per-user install without elevation, machine-scope elevation prompt, path escape, interrupted upgrade, rollback failure, user-data preservation, explicit data-removal consent, and proof that installer success does not imply runtime readiness.
