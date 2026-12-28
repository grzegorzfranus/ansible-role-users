# Changelog

All notable changes to this User Management role will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.6](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.5.5...v1.5.6) (2026-12-28)


### Dependencies

* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.2 in the minor-and-patch group ([#50](https://github.com/grzegorzfranus/ansible-role-users/issues/50)) ([fee1a8c](https://github.com/grzegorzfranus/ansible-role-users/commit/fee1a8c1b960df7a2e4b74c906333ea09216bfb7))

## [1.5.5](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.5.4...v1.5.5) (2026-12-21)


### Dependencies

* **deps:** bump raven-actions/actionlint from 2.2.0 to 2.3.0 in the minor-and-patch group ([#48](https://github.com/grzegorzfranus/ansible-role-users/issues/48)) ([514d5ae](https://github.com/grzegorzfranus/ansible-role-users/commit/514d5aea890e15d283d414a94af8cbdecdc5871c))

## [1.5.4](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.5.3...v1.5.4) (2026-10-19)


### CI/CD

* **release:** delete the release PR's CI run before the Merge Check Gate status ([#45](https://github.com/grzegorzfranus/ansible-role-users/issues/45)) ([#46](https://github.com/grzegorzfranus/ansible-role-users/issues/46)) ([5a8f825](https://github.com/grzegorzfranus/ansible-role-users/commit/5a8f8256c38278924eff4d3853a54943efe21bb2))

## [1.5.3](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.5.2...v1.5.3) (2026-10-17)


### CI/CD

* **release:** delete the approval-required CI runs of release pull requests ([#42](https://github.com/grzegorzfranus/ansible-role-users/issues/42)) ([#43](https://github.com/grzegorzfranus/ansible-role-users/issues/43)) ([47497a4](https://github.com/grzegorzfranus/ansible-role-users/commit/47497a47b81466fa97908bdb4d05c2e7b4090120))

## [1.5.2](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.5.1...v1.5.2) (2026-10-17)


### Documentation

* **readme:** describe the current CI and release pipelines ([#39](https://github.com/grzegorzfranus/ansible-role-users/issues/39)) ([#40](https://github.com/grzegorzfranus/ansible-role-users/issues/40)) ([5ca6f39](https://github.com/grzegorzfranus/ansible-role-users/commit/5ca6f39b615fe7586970840b5daee0a1c511f50f))

## [1.5.1](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.5.0...v1.5.1) (2026-10-17)


### CI/CD

* **workflows:** align Dependabot, release and CI workflows with github-workflows ([#36](https://github.com/grzegorzfranus/ansible-role-users/issues/36)) ([#37](https://github.com/grzegorzfranus/ansible-role-users/issues/37)) ([321c8b8](https://github.com/grzegorzfranus/ansible-role-users/commit/321c8b880f6a6d52525f38947f2139560ae73709))

## [1.5.0](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.4.0...v1.5.0) (2026-10-12)


### Features

* **users:** remove foreign sudoers drop-ins and removed users' main sudoers rules ([#33](https://github.com/grzegorzfranus/ansible-role-users/issues/33)) ([db9b3ba](https://github.com/grzegorzfranus/ansible-role-users/commit/db9b3bad3bf0ce1be588b4074a10cd4bcd0b15bf))

## [1.4.0](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.3.1...v1.4.0) (2026-08-21)


### Features

* **users:** add per-user sudoers file generation ([#29](https://github.com/grzegorzfranus/ansible-role-users/issues/29)) ([627c268](https://github.com/grzegorzfranus/ansible-role-users/commit/627c268e4134b7596b2a05a2690712adcddb49c1))

## [1.3.1](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.3.0...v1.3.1) (2026-08-21)


### CI/CD

* **users:** align workflows and tooling configs with wireguard standard ([#27](https://github.com/grzegorzfranus/ansible-role-users/issues/27)) ([9ac549c](https://github.com/grzegorzfranus/ansible-role-users/commit/9ac549ce51b5915e8d4368108a18985f139208c5))

## [1.3.0](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.2.5...v1.3.0) (2026-07-21)


### Features

* **metadata:** add support for Ubuntu 26.04 Resolute and Debian 13 Trixie in metadata and Molecule CI ([#21](https://github.com/grzegorzfranus/ansible-role-users/issues/21)) ([a05640a](https://github.com/grzegorzfranus/ansible-role-users/commit/a05640a8caaa01166edefbc75010c50d6ae9a224))

## [1.2.5](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.2.4...v1.2.5) (2026-07-21)


### Code Refactoring

* **vars:** fix variable precedence and scoping in users role ([#18](https://github.com/grzegorzfranus/ansible-role-users/issues/18)) ([a895918](https://github.com/grzegorzfranus/ansible-role-users/commit/a895918185c70355da83408617ae661fd70a33ef))

## [1.2.4](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.2.3...v1.2.4) (2026-07-21)


### CI/CD

* **13:** upgrade github workflows to v3.0.1 and update documentation ([#14](https://github.com/grzegorzfranus/ansible-role-users/issues/14)) ([1839a16](https://github.com/grzegorzfranus/ansible-role-users/commit/1839a1686d5700062e01e0e4227430672ebe1603))

## [1.2.3](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.2.2...v1.2.3) (2026-06-29)


### Miscellaneous

* migrate workflows to github-workflows and align configuration ([#11](https://github.com/grzegorzfranus/ansible-role-users/issues/11)) ([a27a957](https://github.com/grzegorzfranus/ansible-role-users/commit/a27a957c4fb74a60a105e6ebe67188e1a5e26a9a))

## [1.2.2](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.2.1...v1.2.2) (2026-06-02)


### Code Refactoring

* standardize comments, headers, and validations ([#8](https://github.com/grzegorzfranus/ansible-role-users/issues/8)) ([944820c](https://github.com/grzegorzfranus/ansible-role-users/commit/944820c18f4686e677d3415e701d32c9de718374))

## [1.2.1](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.2.0...v1.2.1) (2026-05-24)


### Documentation

* standardize .gitignore and README.md structure to match tailsca… ([#6](https://github.com/grzegorzfranus/ansible-role-users/issues/6)) ([98447e9](https://github.com/grzegorzfranus/ansible-role-users/commit/98447e96ffdd09e373a253d0e21176d90c620e98))

## [1.2.0](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.1.0...v1.2.0) (2026-05-22)


### Features

* **ci:** enterprise hardening for users role CI/CD workflows ([#4](https://github.com/grzegorzfranus/ansible-role-users/issues/4)) ([34e79bf](https://github.com/grzegorzfranus/ansible-role-users/commit/34e79bf8a67cfcee1f382caf6023b31c58968aae))

## [1.1.0](https://github.com/grzegorzfranus/ansible-role-users/compare/v1.0.5...v1.1.0) (2026-05-21)


### Features

* migrate to centralized CI, Release Please, and Galaxy publish ([#2](https://github.com/grzegorzfranus/ansible-role-users/issues/2)) ([0c274e5](https://github.com/grzegorzfranus/ansible-role-users/commit/0c274e5d54b97bb3a0062f6df5412c7d6c952bcc))

## [1.0.5] - 2026-05-18

### Fixed
- Upgraded `actions/checkout` from v4 to v6 (Node.js 24 compatible)
- Upgraded `actions/setup-python` from v5 to v6 (Node.js 24 compatible)

### Changed
- Standardized workflow and job naming to enterprise convention (Numbered Title Case)

## [1.0.4] - 2025-11-29

### Fixed 🔧
- Replaced deprecated top-level fact variables with `ansible_facts[]` syntax to resolve `INJECT_FACTS_AS_VARS` deprecation warning
  - `ansible_hostname` → `ansible_facts['hostname']`
  - `ansible_date_time.*` → `ansible_facts['date_time']['*']`
  - `ansible_os_family` → `ansible_facts['os_family']`
- Updated all task files, defaults, and molecule tests to use the new fact access pattern

### Changed 🔄
- Updated minimum Ansible version requirement from 2.15 to 2.17
- Verified full compatibility with Ansible 2.20

### Documentation 📚
- Added note about Ansible internal deprecation warning (`to_native` import in `authorized_key` module)
- Clarified that the deprecation warning is an Ansible core issue, not a role defect
- Updated README.md with Ansible version requirements and known issues section

### Compatibility ✅
- Tested and validated with ansible-core 2.17, 2.18, 2.19, and 2.20
- Full compliance with ansible-core 2.24 deprecation requirements
- The `ansible.builtin.authorized_key` module deprecation warning is cosmetic and does not affect functionality

## [1.0.3] - 2025-08-08

### Changed 🔄
- Respect configured `users_password_hash_algorithm` and remove deterministic salt usage in password hashing
- Use list type for `user.groups` instead of comma-joined string
- Simplify SSH directory group ownership default to rely on system defaults
- Remove non-idempotent `chage` command task (use `user.expires` instead)

### Added ✅
- New `users_overwrite_existing` default (false): when a user already exists, do not update password or other attributes unless `force` (per user) or `users_overwrite_existing` is true
- Password and attribute updates now conditionally apply only when creating a user or when overwrite is enabled
- Replace deprecated/legacy loops with modern style only where needed (kept structure consistent)
 - Password files are now written only when at least one password is generated (new users or overwrite)

### Fixed 🔧
- Molecule: Fix play name casing to start with uppercase (ansible-lint name[casing])
- Use `ansible.builtin.command` FQCN and add justified `# noqa command-instead-of-module` for systemd readiness check
- Replace unnecessary `shell` tasks in verify with modules/`command` invocations
- Address YAML long-line warnings by folding messages in `tasks/assert.yml`
- Remove `md5` from allowed hash algorithms in assertions and docs
- Clean `meta/main.yml` by removing non-standard `galaxy_tags` under platform entries

### Security 🔐
- Disallow weak `md5` hashing; only `sha512` and `sha256` accepted
- Narrow potential overuse of salts by letting `password_hash` generate a secure random salt

### Linting ✅
- ansible-lint: 0 failures on role and Molecule files
- yamllint: warnings addressed in assertions file

## [1.0.2] - 2025-06-27

### Changed 🔄
- **Professional Workflow Naming** - Renamed `galaxy.yml` to `publish-to-galaxy.yml` for better clarity
- **CI Pipeline Rebranding** - Renamed `ci.yml` to `test-and-validation.yml` with professional naming
- **Enhanced CI/CD Presentation** - Added emoji indicators throughout all GitHub Actions workflows
- **Improved Job Organization** - Renamed workflow jobs for better semantic meaning and clarity
- **Step Name Clarity** - Enhanced step descriptions with more specific and professional language

### Fixed 🔧
- **CI Badge Reference** - Updated README.md CI status badge to point to renamed `test-and-validation.yml` workflow
- **Documentation Consistency** - Fixed broken badge link that was still referencing old `ci.yml` workflow file

### Workflow Improvements 🚀
- **Galaxy Publishing**: Changed to `📦 Publish to Ansible Galaxy` with descriptive emoji
- **Testing Pipeline**: Updated to `🧪 Test & Validation Pipeline` for professional appearance
- **Job Naming**: Consistent professional naming across all workflows
- **Step Emojis**: Added relevant emoji to all workflow steps:
  - 📥 Check out the codebase
  - 🐍 Set up Python 3
  - 📦 Install dependencies / Install Ansible dependencies
  - 🔍 Lint code
  - 🧪 Molecule test
  - 🚀 Upload role to Ansible Galaxy / Run molecule test

### Repository Organization 📁
- **Workflow Consolidation**: Two professionally named workflows for complete CI/CD pipeline
- **Consistency**: Aligned all workflow naming and emoji usage for cohesive presentation
- **Documentation**: Enhanced workflow readability and maintenance across the board
- **Badge Accuracy**: Ensured CI status badges reflect current workflow structure

### Validation Enhancements 🧪
- **Professional Assert Naming**: Updated assert.yml task names with 🧪 emoji for consistency
- **Enhanced Error Messages**: Improved fail_msg with ❌ emoji and detailed variable information
- **Success Feedback**: Added success_msg with ✅ emoji showing validated values and configuration details
- **Verbose Validation**: Removed `quiet: true` parameter for better debugging visibility
- **Descriptive Error Context**: Enhanced error messages with security recommendations and valid examples
- **Troubleshooting Support**: Added helpful format examples and valid ranges in validation messages

### Task Enhancement 📋
- **Main Task Emojis**: Added descriptive emojis to all main.yml task names for better readability
  - 🔧 OS-specific variable gathering
  - 🧪 Role variable validation
  - 👥 User account creation
  - 🗑️ User account removal
- **Visual Task Flow**: Enhanced task identification with semantic emojis matching functionality
- **Consistent Naming**: Aligned main tasks with professional emoji standards across the role

### Documentation Enhancement 📚

## [1.0.1] - 2025-05-18

### Added ✅
- Initial user management functionality
- Support for user creation and removal
- SSH key management capabilities
- Password generation and handling
- Comprehensive testing with Molecule

### Security Features 🔐
- Secure password generation
- SSH key management
- Proper file permissions
- User validation and safety checks

### Technical Implementation 🛠️
- Multi-platform support (Ubuntu, Debian, Rocky Linux)
- Molecule testing framework integration
- Ansible best practices implementation
- Clean task organization and handlers

## [1.0.0] - 2025-05-18

### Added ✅
- **Initial Release** - Complete user management role for Linux systems
- **User Creation** - Support for creating users with custom configurations
- **User Removal** - Safe user deletion with optional home directory cleanup
- **SSH Key Management** - Automated SSH key deployment and management
- **Password Handling** - Secure password generation and setting
- **Multi-Platform Support** - Compatibility with Ubuntu, Debian, and Rocky Linux
- **Comprehensive Testing** - Full Molecule test suite with multi-distribution support
- **Documentation** - Complete README with usage examples and variable documentation

### Initial Features 🚀
- **User Management**: Create and remove users with configurable parameters
- **Security**: SSH key management and secure password handling
- **Flexibility**: Customizable user attributes (shell, home directory, groups)
- **Validation**: Input validation and error handling
- **Testing**: Automated testing across multiple Linux distributions
- **CI/CD**: GitHub Actions workflows for continuous integration
