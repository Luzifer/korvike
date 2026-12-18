# 1.4.0 / 2026-12-18

  * feat: add `markdownUnsafe` for when you need more HTML in your MD
  * chore: update github.com/Luzifer/korvike/functions to v1.4.0
  * fix(deps): update module github.com/yuin/goldmark/v2 to v2.2.0 (#24)

# 1.3.2 / 2026-12-18

* Bugfixes
  * chore(deps): update module golang.org/x/net to v0.65.0 [security] (#22)
  * fix(deps): update module github.com/yuin/goldmark/v2 to v2.1.17 (#23)

# 1.3.1 / 2026-11-13

* Improvements
  * chore: document safe functions and deprecations

* Bugfixes
  * fix(sec): prohibit embedded HTML and unsafe links
  * chore: update github.com/Luzifer/korvike/functions to v1.3.1
  * chore: update github.com/yuin/goldmark/v2 to v2.1.16

# 1.3.0 / 2026-11-12

* New Features
  * feat: add `extractMarkdownFrontmatter` and `extractMarkdownContent`

* Bugfixes
  * chore(deps): update module github.com/go-jose/go-jose/v4 to v4.1.6 [security] (#16)
  * chore(deps): update module golang.org/x/crypto to v0.59.0 [security] (#20)
  * chore(deps): update module golang.org/x/net to v0.62.0 [security] (#17)
  * chore(deps): update module golang.org/x/sys to v0.50.0 [security] (#21)
  * fix(deps): update module github.com/luzifer/rconfig/v2 to v2.6.3 (#19)
  * fix(deps): update module go.yaml.in/yaml/v3 to v3.0.6 (#18)

# 1.2.3 / 2026-10-25

  * chore(deps): update module golang.org/x/net to v0.61.0 [security] (#14)

# 1.2.2 / 2026-09-17

  * fix(sec): update transitive dependencies
  * fix(deps): update module github.com/luzifer/go_helpers/env to v0.5.4 (#12)
  * fix(deps): update module github.com/luzifer/korvike/functions to v1.2.1 (#13)
  * fix(deps): update module github.com/stretchr/testify to v1.12.1 (#11)

# 1.2.1 / 2026-08-20

  * fix: use proper indent of 2 spaces
  * fix(deps): update module github.com/stretchr/testify to v1.12.0 (#10)
  * chore(sec): force-upgrade transitive dependencies

# 1.2.0 / 2026-06-30

  * feat: add `fromYaml` and `toYaml` functions

# 1.1.0 / 2026-06-30

  * feat: add safe template function mode
  * fix(security): force upgrade golang.org/x/... modules

# 1.0.5 / 2026-05-06

  * chore: resolve linter errors
  * fix: update dependencies

# 1.0.4 / 2025-01-28

  * Update go dependencies

# 1.0.3 / 2024-12-12

  * Update Go dependencies

# 1.0.2 / 2024-04-19

  * Update dependencies

# 1.0.1 / 2024-03-08

  * Update dependencies

# 1.0.0 / 2024-02-29

  * Breaking: Add sprig functions, replace some internal ones
  * Replace old build-system

**Breaking changes:**

- Function `env` no longer takes a default, use `env "MYVAR" | default "..."`
- Function `file` no longer takes a default, use `file "[filename]" | default "..."`
- Function `now` returns `time.Time`, use `now | date "[format]"`
- Function `split` now has reversed parameters `split <sep> <str>`
- Function `vault` no longet takes a default, use `vault "key" "field" | default "..."`
- Removed function `b64decode`, use `b64dec`
- Removed function `b64encode`, use `b64enc`
- Removed function `hash`, use `sha1sum` / `sha256sum` / `sha512sum`

# 0.13.0 / 2022-03-30

  * Add basic string manipulation `join` and `split`
  * Upgrade dependencies, update mod-files

# 0.12.0 / 2021-12-11

  * Add urlescape function

# 0.11.0 / 2021-08-30

  * Add support for b64decode

# 0.10.0 / 2021-04-11

  * Add "hash" template function

# 0.9.0 / 2021-03-22

  * Add support for executing sub-templates

# 0.8.2 / 2021-03-09

  * Update dependencies

# 0.8.1 / 2020-11-06

  * Fix: Update go.sum file in main dir

# 0.8.0 / 2020-11-06

  * Update blackfriday

# 0.7.1 / 2020-04-08

  * Fix tests

# 0.7.0 / 2020-04-08

  * Make blackfriday markdown available

# 0.6.1 / 2019-07-28

  * Fix: Update repo-runner config for go modules

# 0.6.0 / 2019-07-28

  * Add AppRole support into `vault` function
  * Add go modules support (remove old vendoring)
  * README updates
  * Replace build image

# 0.5.0 / 2018-05-31

  * Add b64encode as a function
  * Fix Copyright line in LICENSE

# 0.4.1 / 2017-06-20

  * Fix: New dependencies were missing in vendoring

# 0.4.0 / 2017-06-20

  * Add `vault` template function

# 0.3.0 / 2017-04-17

  * Add 'now' function and function tests

# 0.2.1 / 2017-02-14

  * Add builder config
  * Add dependencies
  * Add export for template functions

# 0.2.0 / 2016-08-24

  * Add ability to include files

# 0.1.0 / 2016-07-31

  * initial version
