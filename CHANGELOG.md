# Changelog

## [v1.0] (2026-07-21)

- Initial commit

## [v1.1] (2026-07-27)

- Added proper README.md
- Fixed descriptions

## [v1.2] (2026-10-21)

- Manage `RDS_LOGIN_EVENTS` with dedicated detector and organization feature resources
- Ignore `additional_configuration` drift on `RDS_LOGIN_EVENTS`, which the GuardDuty API updates outside of Terraform

## [v2.0] (2026-12-28)

- Support for AWS provider v6 (`>= 5.8, < 7.0`)

## [v3.0] (2026-12-28)

- Require AWS provider v6 (`>= 6.0, < 7.0`)
