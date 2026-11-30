# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.8.9] 2026-11-30

* [PR-59](https://github.com/itk-dev/foreningsmentor/pull/58)
  * Quaterly maintanence
  * Update drupal core major version 10 -> 11

## [1.8.8] 2026-11-18

* [PR-61](https://github.com/itk-dev/foreningsmentor/pull/61)
  * Security update drupal/core 10.6.19 => 10.6.22 ([PSA-2026-11-16](https://www.drupal.org/psa-2026-11-16),
    SA-CORE-2026-017, SA-CORE-2026-018)
  * Updated symfony/* packages that drupal/core-recommended 10.6.22 requires
  * Security update drupal/field_permissions 1.5.0 => 1.6.0 (SA-CONTRIB-2026-288, SA-CONTRIB-2026-289)

## [1.8.7] 2026-11-03

* Switched to the maintained nginx/nginx-unprivileged image (replaces archived nginxinc/nginx-unprivileged).

## [1.8.6] 2026-10-29

* [PR-58](https://github.com/itk-dev/foreningsmentor/pull/58)
  * Drupal contrib module update

## [1.8.5] 2026-10-14

* [PR-55](https://github.com/itk-dev/foreningsmentor/pull/55)
  * Security drupal core 10.6.9 => 10.6.19
  * Removed chx/drupal-issue-fork

## [1.8.4] 2026-05-21

* Updated bundles and applied templates.
* Cleaned up composer requirements and patches.

## [1.8.3] 2026-05-04

* Disabled translation extractor module

## [1.8.2] 2026-05-04

* Fixed bug in views export

## [1.8.1] - 2026-04-17

* [PR-49](https://github.com/itk-dev/foreningsmentor/pull/49)
  * Security update

## [1.8.0] 2026-03-16

* [PR-47](https://github.com/itk-dev/foreningsmentor/pull/47)
  * Add signup entity.
  * Add signup -> child/parent conversion
  * Add additional mails to be send on signup.
  * Add referer to signup form

## [1.7.3] 2026-01-13

* [PR-45](https://github.com/itk-dev/foreningsmentor/pull/45)
  * Enable memcache module.
  * Reverted mail twig rendering code refactor.

## [1.7.2] 2025-11-17

* [PR-42](https://github.com/itk-dev/foreningsmentor/pull/42)
  * Ran composer update.
  * Simplified javascript and css handling in Foreningsmentor theme.
  * Replaced scss with css and added bootstrap libraries to codebase instead of importing with yarn.

## [release/1.7.1] 2025-07-07 (not tagged)

* [PR-40](https://github.com/itk-dev/foreningsmentor/pull/40)
  * Prepare for drupal 11 in custom and contrib modules
  * Add ITK-dev template for github actions

## [1.7.0] 2025-04-01

* [PR-39](https://github.com/itk-dev/foreningsmentor/pull/39)
   Upgrade Drupal to 10.4.5

## [1.6.2] - 2025-03-12

* [PR-36](https://github.com/itk-dev/foreningsmentor/pull/36)
  Add labels to Woodpecker workflow

## [1.6.1] - 2025-02-20

* [PR-35](https://github.com/itk-dev/foreningsmentor/pull/35)
  Feature/security update

## [1.6.0] 2024-11-26

* Automatic deployment setup.
* Upgrade Drupal to 10.3.10
* Upgrade outdated contrib modules
* Upgrade php (8.3)
* Upgrade docker setup

## [1.5.1]

* Upgrade Drupal to 10.1.6

## [1.5.0] 2023-10-05

* Upgrade Drupal to 10.1.3
* Update config to match drupal version
* Move Address dawa to custom modules for the time being.

## [1.4.0] - 2023-09-01

* Update contrib modules and custom to be ready for d-10

## [1.3.1] - 2023-08-10

* [PR-21](https://github.com/itk-dev/foreningsmentor/pull/21)
  Fixed mailer configuration.

## [1.3.0]

## [1.2.10]

* Fixed null issue with mentor/forlob view.

## [1.2.9]

* Upgraded drupal/core.

## [1.2.8]

* Fixed waiting list issue.

## [1.2.5]

* Merge pull request #9: Updated drupal and added web_accessibility_statement module.

## [1.2.1]

* Removed pagination from volunteer list.
* Sorted club listings.

## [1.2.0]

* Security fixes.

## [1.1.4]

* Added siteimprove config.

## [1.1.3]

* Fixed mentor list issues.

## [1.1.2]

* Fixed image sizes.

## [1.1.1]

* Add siteimprove.

## [1.1.0]

* Drupal 8.7.

## [1.0.0]

* First version

[Unreleased]: https://github.com/itk-dev/foreningsmentor/compare/1.8.8...HEAD
[1.8.8]: https://github.com/itk-dev/foreningsmentor/compare/1.8.7...1.8.8
[1.8.7]: https://github.com/itk-dev/foreningsmentor/compare/1.8.6...1.8.7
[1.8.6]: https://github.com/itk-dev/foreningsmentor/compare/1.8.5...1.8.6
[1.8.5]: https://github.com/itk-dev/foreningsmentor/compare/1.8.4...1.8.5
[1.8.4]: https://github.com/itk-dev/foreningsmentor/compare/1.8.3...1.8.4
[1.8.3]: https://github.com/itk-dev/foreningsmentor/compare/1.8.2...1.8.3
[1.8.2]: https://github.com/itk-dev/foreningsmentor/compare/1.8.1...1.8.2
[1.8.1]: https://github.com/itk-dev/foreningsmentor/compare/1.7.0...1.8.1
[1.8.0]: https://github.com/itk-dev/foreningsmentor/compare/1.7.3...1.8.0
[1.7.3]: https://github.com/itk-dev/foreningsmentor/compare/1.7.2...1.7.3
[1.7.2]: https://github.com/itk-dev/foreningsmentor/compare/1.7.0...1.7.2
[1.7.0]: https://github.com/itk-dev/foreningsmentor/releases/tag/1.7.0
[1.6.2]: https://github.com/itk-dev/foreningsmentor/releases/tag/1.6.2
[1.6.1]: https://github.com/itk-dev/foreningsmentor/releases/tag/1.6.1
[1.6.0]: https://github.com/itk-dev/foreningsmentor/compare/1.5.1...1.6.0
[1.5.1]: https://github.com/itk-dev/foreningsmentor/compare/1.5.0...1.5.1
[1.5.0]: https://github.com/itk-dev/foreningsmentor/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/itk-dev/foreningsmentor/compare/1.3.1...1.4.0
[1.3.1]: https://github.com/itk-dev/foreningsmentor/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/itk-dev/foreningsmentor/compare/1.2.10...1.3.0
[1.2.10]: https://github.com/itk-dev/foreningsmentor/compare/1.2.9...1.2.10
[1.2.9]: https://github.com/itk-dev/foreningsmentor/compare/1.2.8...1.2.9
[1.2.8]: https://github.com/itk-dev/foreningsmentor/compare/1.2.5...1.2.8
[1.2.5]: https://github.com/itk-dev/foreningsmentor/compare/1.2.1...1.2.5
[1.2.1]: https://github.com/itk-dev/foreningsmentor/compare/1.2.0...1.2.1
[1.2.0]: https://github.com/itk-dev/foreningsmentor/compare/1.1.4...1.2.0
[1.1.4]: https://github.com/itk-dev/foreningsmentor/compare/1.1.3...1.1.4
[1.1.3]: https://github.com/itk-dev/foreningsmentor/compare/1.1.2...1.1.3
[1.1.2]: https://github.com/itk-dev/foreningsmentor/compare/1.1.1...1.1.2
[1.1.1]: https://github.com/itk-dev/foreningsmentor/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/itk-dev/foreningsmentor/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/itk-dev/foreningsmentor/releases/tag/1.0.0
