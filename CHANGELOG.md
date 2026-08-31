# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

## 5.0.0 - 2026-08-31

> {warning} This release requires Craft CMS 5.5+, Craft Commerce 5.0+, and PHP 8.2+.

### Added
- Craft CMS 5.5+ and Craft Commerce 5 support ([#15](https://github.com/sjelfull/craft-ordernotes/pull/15))
- Template usage documentation for front-end order notes display (`craft.orderNotes`)
- CI: MySQL + Postgres Pest matrix, PHPStan, and ECS

### Fixed
- Order note timestamps now respect the user’s configured timezone

### Changed
- Requires Craft CMS `^5.5`, Craft Commerce `^5.0`, and PHP `^8.2`
- Control panel order notes continue to mount on Commerce’s order edit screen via the `cp.commerce.order.edit` hook (asset/JS registration) into `#orderHistoryTab`, which remains present in Commerce 5

### Notes
- Plugin `schemaVersion` remains `2.0.0` — no database schema changes from the 2.x `ordernotes` table

## 2.0.4 - 2020-08-21
### Fixed
- Fixed wrong Composer dependency constraint for Commerce ([#9](https://github.com/sjelfull/craft-ordernotes/pull/9))

## 2.0.3 - 2020-08-20
### Fixed
- Fixed error when calling removed method in Commerce 3 ([#6](https://github.com/sjelfull/craft-ordernotes/issues/6))

## 2.0.2 - 2020-05-04
### Fixed
- Fixed deprecated namespace that warning in Composer ([#5](https://github.com/sjelfull/craft-ordernotes/pull/5))

## 2.0.1 - 2018-04-13
### Changed
- Added newlines to note text
- Added newline filter to email example

## 2.0.0 - 2018-04-07
### Added
- Initial release
