# remote_install Cookbook CHANGELOG

This file is used to list changes made in each version of the remote_install cookbook.

## [3.0.7](https://github.com/sous-chefs/remote_install/compare/v3.0.6...v3.0.7) (2026-12-08)


### Bug Fixes

* **ci:** grant PR title validation access ([b411b2a](https://github.com/sous-chefs/remote_install/commit/b411b2a22d5861e12365babdea25c7c15f3bffd6))

## [3.0.6](https://github.com/sous-chefs/remote_install/compare/v3.0.5...v3.0.6) (2026-08-15)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#48](https://github.com/sous-chefs/remote_install/issues/48)) ([1328644](https://github.com/sous-chefs/remote_install/commit/132864464b8f3b0e026915bd9c3205645f4c786c))
* migrate to Policyfile and repair release workflow ([#59](https://github.com/sous-chefs/remote_install/issues/59)) ([fd9954e](https://github.com/sous-chefs/remote_install/commit/fd9954e91bd05b0ab9fc086d26590888b3244d04))

## [3.0.5](https://github.com/sous-chefs/remote_install/compare/3.0.4...v3.0.5) (2025-10-16)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#48](https://github.com/sous-chefs/remote_install/issues/48)) ([1328644](https://github.com/sous-chefs/remote_install/commit/132864464b8f3b0e026915bd9c3205645f4c786c))

## 3.0.1 - *2023-10-03*

* Fix markdown formatting in the README

## 3.0.0 - *2022-02-23*

* resolved cookstyle error: resources/remote_install.rb:1:1 refactor: `Chef/Deprecations/ResourceWithoutUnifiedTrue`
* Require unified_mode for Chef 18 support
* Require Chef 15.3. for unified_mode support
* Use shared GitHub Actions workflow

## 2.1.5 - *2022-02-08*

* Remove delivery folder

## 2.1.4 - *2021-08-31*

* Standardise files with files in sous-chefs/repo-management

## 2.1.3 - *2021-06-01*

* Standardise files with files in sous-chefs/repo-management

## 2.1.2 - *2021-03-25*

* Fix Changelog formatting issue

## 2.1.1 - *2021-03-25*

* resolved cookstyle error: resources/remote_install.rb:53:28 convention: `Style/RedundantBegin`
* resolved cookstyle error: resources/remote_install.rb:54:9 convention: `Layout/IndentationWidth`
* resolved cookstyle error: resources/remote_install.rb:55:7 convention: `Layout/ElseAlignment`
* resolved cookstyle error: resources/remote_install.rb:56:9 convention: `Layout/IndentationWidth`
* resolved cookstyle error: resources/remote_install.rb:57:7 warning: `Layout/EndAlignment`
* resolved cookstyle error: resources/remote_install.rb:58:1 convention: `Layout/EmptyLinesAroundMethodBody`
* resolved cookstyle error: resources/remote_install.rb:58:1 convention: `Layout/TrailingWhitespace`

## 2.1.0 - *2021-03-15*

* Sous Chefs Adoption
* Fix inspec tests
* Various CookStyle fixes
* Initial public release

## 2.0.0 (2017-08-25)

* Enable full linting and unit/integration testing in Travis
* Minimal RHEL installs don’t ship with `tar` so make sure we install it
* Silence deprecation warnings about ChefSpec.define_matcher
* Use SPDX standard license string in the metadata
* Remove the Rakefile and replace it with Delivery Local Mode
* Add requirements section to the readme
* Fix how specs set the platform and remove report at end
* Convert to a custom resource and require Chef 12.7+

## v1.0.2

* the -v flag for tar is unsupported on older and bsd versions of tar, which is an issue on older platforms

## v1.0.1

* Compute extract path basename based on tarball name.  Add md5 support.
* Allow the basename of extracted directory to be specified.

## v1.0.0
