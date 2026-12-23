# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
where applicable.

## 1.0.8 — 2026-12-23

- Remove a check in the controller maker that could never fail. Current PHPStan reports it.

## 1.0.7 — 2026-12-18

- Update affected Symfony components in the lock file to 8.1.15.

## 1.0.6 — 2026-11-28

- Update the locked Symfony components to 8.1.12 for the November 25 security advisories.

## 1.0.5 — 2026-11-23

- `make:sympress-package` keeps empty objects (`"require-dev": {}`, `"extra": {}`, `"allow-plugins": {}`) when it adds the package to the root `composer.json`; they were rewritten as `[]` and Composer rejected the file.
- YAML service definitions are now added inside the `services:` block instead of at the end of the file, where a following `when@dev:` or `parameters:` key swallowed them.
- `make:asset-entry --path` strips only a leading `./`; paths such as `./.config/x.ts` no longer land elsewhere and a leading `..` is rejected.
- The default `webpack.config.js` calls `Encore.isProduction()` so output cleanup works again outside production.
- Generated `block.json` writes `"attributes": {}` and generated JavaScript literals no longer escape `/`.
- Service file and `webpack.config.js` updates apply the same symlink/traversal checks as other generated files.
- CI: let Dependabot update GitHub Actions pins.

## 1.0.4 — 2026-11-16

- Validate the `make:data-provider --method` option as a PHP identifier so it can no longer inject code into the generated class.
- Reject `make:asset-entry --path` values that leave the package (traversal segments, absolute paths, symlink escapes).
- Restrict `make:asset-entry --handle` to lowercase letters, digits, `-` and `_` so it cannot break out of the generated source comment.
- `make:block` now fails instead of silently overwriting an existing `block.json`, editor/frontend entry or view template.
- CI: pin `sympress/workflows` to v1.3.2.

## 1.0.3 — 2026-11-06

- Use the Symfony 8.1.11 security patches released on November 4.
