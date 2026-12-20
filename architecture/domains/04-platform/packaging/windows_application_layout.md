<!--
PROJECT: MT5.5
REPOSITORY: https://github.com/Mohammad8917/mt5.5
AUTHOR: Mohamad Hasanzadeh

FILE_ID: MT55-MD-0079
FILE_NAME: windows_application_layout.md
FILE_PATH: architecture/domains/04-platform/packaging/windows_application_layout.md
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
PRIMARY_RESPONSIBILITY: Defines the canonical filesystem layout and directory ownership of an installed Windows MT5.5 application.
SCOPE: Installation root, executable/resource/configuration/data/log/cache directory roles, writable permissions, and path stability across upgrades.
OUT_OF_SCOPE: Installer execution, upgrade/uninstall orchestration, runtime repository schema, and user-specific configuration semantics.
OWNER: 04-platform
MAINTAINER: TBD

ALLOWED_DEPENDENCIES: Windows filesystem capability contracts, application packaging requirements, platform resource ownership, and persistence directory requirements only.
FORBIDDEN_DEPENDENCIES: Embedding runtime code behavior, domain-specific data schema, writing outside approved roots, and assuming elevated privileges.
DEPENDENCY_DIRECTION: Packaging establishes the installed path layout; platform/runtime and persistence components consume their assigned paths without owning installer mechanics.
UPSTREAM_DEPENDENCIES: Section 09 CI/package/release requirements; Windows filesystem/security capabilities; 15-persistence directory needs.
DOWNSTREAM_CONSUMERS: Windows installer boundary, runtime path configuration, persistence storage, and packaging validation.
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
DATA_OWNERSHIP: 04-platform owns canonical installed directory layout and path-role definitions. 15-persistence owns stored record formats; installer file owns installation actions.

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

# Windows Application Filesystem Layout

## 1. Responsibility and boundary

This specification defines stable Windows installation and writable-directory roles. It does not execute installation, define persistence record schemas, or choose application configuration semantics.

The installed application MUST separate immutable program files from mutable user data. Runtime components receive approved paths from the platform path configuration boundary; they MUST NOT construct arbitrary paths from the current working directory.

## 2. Directory roles

The layout distinguishes these roles:
- INSTALL_ROOT: application binaries and immutable packaged resources;
- CONFIG_ROOT: user-scoped configuration and non-secret preferences;
- DATA_ROOT: durable application records and evidence owned by 15-persistence;
- LOG_ROOT: operational logs and diagnostic artifacts subject to 14-safety constraints and 15-persistence lifecycle policy;
- CACHE_ROOT: regenerable, non-authoritative cache data;
- TEMP_ROOT: short-lived staging files, never treated as committed records;
- BACKUP_ROOT: separately governed backup destination, not assumed to be inside the live data root.

For a machine-wide installation, INSTALL_ROOT is under the approved Program Files location. For a per-user installation, it is under the user's approved LocalAppData Programs location. The selected installation scope MUST be explicit and recorded by the installer.

CONFIG_ROOT and DATA_ROOT are user-scoped and MUST NOT be placed inside INSTALL_ROOT. The default user-scoped roots are under the Windows application-data locations selected by the approved platform path policy. Exact product-specific subdirectory names are versioned packaging metadata, not inferred by domain code.

## 3. Write and privilege rules

INSTALL_ROOT is read-only to the normal application process. Runtime MUST NOT request elevation merely to write logs, configuration, cache, evidence, or user data.

Writable roots MUST be created with least-privilege access controls and per-user isolation. Shared machine-wide writable directories require a separately approved security decision and explicit ACL policy; they are not the default.

All resolved paths MUST be canonicalized and checked to remain within their assigned root. Path traversal, unexpected reparse-point/symlink redirection, alternate data-stream abuse, and root substitution MUST be rejected or handled as an explicit security failure.

## 4. Upgrade and uninstall stability

Application upgrades MUST preserve CONFIG_ROOT, DATA_ROOT, LOG_ROOT, and BACKUP_ROOT unless a separately approved migration explicitly changes them. A versioned layout migration must be staged, recoverable, and validated before the new runtime depends on it.

Uninstall removes only installer-owned program files and explicitly installer-owned shortcuts/registration. User configuration, records, evidence, logs, and backups are preserved by default. Destructive user-data removal requires a separate, explicit, informed user choice and must obey 14-safety and 15-persistence retention/deletion policy.

## 5. Terminal and external application boundary

The application MUST NOT assume that the MetaTrader 5 terminal installation directory is writable or use it as the project's data root. Terminal discovery and interaction use the 07-terminal/04-platform contracts. Broker or terminal-owned files remain outside this layout unless an explicitly approved integration contract says otherwise.

## 6. Failure behavior

If a required root is unavailable, inaccessible, redirected, or has unexpected permissions, the application MUST report a typed path/permission failure and remain non-operational for capabilities requiring that root. It MUST NOT silently fall back to the current working directory, INSTALL_ROOT, or an unapproved alternate location.

## 7. Dependency direction

Windows filesystem/security capabilities + approved packaging requirements + 15-persistence directory needs → canonical path-role layout → installer and runtime path consumers.

The layout does not depend on installer implementation or persistence schema.

## 8. Required verification

Verify machine/per-user scope resolution, root separation, no runtime writes to INSTALL_ROOT, ACL isolation, path traversal/reparse-point rejection, upgrade path stability, preservation of user data on uninstall, and no fallback to the working directory.
