# Modernization of contributte/openapi — Design

**Date:** 2026-07-31
**Status:** Approved
**Fork:** `AdamFiser/contributte_openapi` (upstream: `contributte/openapi`)

## Goal

Improve this fork of `contributte/openapi` with changes written so they can be contributed
back upstream. Every change must be small, self-contained, and defensible against the
OpenAPI Specification text.

Success is measured by merged upstream pull requests, not by local commits.

## Context

The fork is currently identical to upstream (`git log upstream/master..master` is empty).
The library is a plain data model: 29 classes under `src/Schema/`, each exposing
`fromArray()` / `toArray()`, plus a Tracy panel and one `Helpers::merge()` utility.

Baseline verified on 2026-07-31: `vendor/bin/tester -s -p php -C tests/Cases` reports
`OK (18 tests, 3.4 seconds)` on PHP 8.3.31.

### What is already done

Contrary to first expectations, the infrastructure needs almost nothing:

- CI already tests PHP 8.2, 8.3, 8.4 and 8.5 plus a `--prefer-lowest` job, via the shared
  `contributte/.github` reusable workflows.
- `.editorconfig` and `.gitattributes` are present.
- `composer outdated --direct` reports exactly one stale dependency:
  `contributte/phpstan 0.2 → 0.3.1`.

All OpenAPI 3.1 *fields* are likewise already implemented: `jsonSchemaDialect`, `webhooks`,
`Info::summary`, `License::identifier`, `Components::pathItems`, `mutualTLS`,
`Reference::summary`/`description`, and optional `paths`.

### What is actually broken

The library rejects or silently mangles valid OpenAPI documents. Five defects were
confirmed by running code against the library, not by reading it:

```
[FAIL] OAuthFlow::fromArray implicit (no tokenUrl/refreshUrl)
       => TypeError: OAuthFlow::__construct(): Argument #2 ($tokenUrl) must be of type string, null given
[FAIL] SecurityScheme oauth2 with only authorizationCode flow
       => InvalidArgumentException: Attribute "flows" is missing required key "implicit".
[FAIL] SecurityScheme http+bearer without bearerFormat
       => InvalidArgumentException: Attribute "bearerFormat" is required for type "http" and scheme "bearer".
[OK]   Contact vendor extension round-trip
       => {"name":"API Team"}        <-- x-internal-id was silently dropped
[FAIL] Paths with x- extension alongside a path
       => TypeError: PathItem::fromArray(): Argument #1 must be of type array, string given
[FAIL] Responses with x- extension
       => TypeError: Response::fromArray(): Argument #1 must be of type array, string given
```

`Callback` was checked for the same map-shaped pattern and is unaffected: it is a
pass-through over a plain array, so `x-` keys round-trip correctly.

Each defect contradicts the specification. The relevant tables in OAS 3.0.4 and OAS 3.1.1
are word-for-word identical, so **all five are bugs against 3.0 as well as 3.1**:

| # | Defect | Specification text |
|---|--------|--------------------|
| 1 | `OAuthFlow` requires all four URL/scope fields | `refreshUrl` is not REQUIRED; `authorizationUrl` applies only to `implicit`/`authorizationCode`; `tokenUrl` only to `password`/`clientCredentials`/`authorizationCode`; `scopes` is REQUIRED but MAY be empty |
| 2 | `oauth2` requires all four flow types | OAuth Flows Object marks **no field** as REQUIRED |
| 3 | `bearerFormat` required for `http`+`bearer` | "A **hint** to the client … primarily for documentation purposes" — optional |
| 4 | `Contact::toArray()` drops `x-` extensions | "This object MAY be extended with Specification Extensions" |
| 5 | `Paths` with an `x-` key breaks parsing | Same clause for the Paths Object |

The strongest argument for upstream: the **official OAuth Flow Object example from the
specification itself** (an `implicit` flow without `tokenUrl`, alongside `authorizationCode`)
cannot be parsed by this library. Defects 1 and 2 compound to make it fail.

## Design

### Principle

Validate only what the specification requires, under the conditions the specification
states. Where the specification permits something, the library must not reject it.

### Fixes

**`OAuthFlow`** — make `authorizationUrl`, `tokenUrl` and `refreshUrl` nullable. Keep
`scopes` mandatory (it may be an empty map). `toArray()` emits only non-null fields.
Per-flow required-field validation does not belong here: an `OAuthFlow` does not know which
flow type it represents.

**`SecurityScheme::setFlows()`** — replace "all four keys must be present" with "at least
one, and every key must be known". This method does know the flow type of each entry, so it
performs the conditional validation:

- `implicit` → requires `authorizationUrl`
- `password`, `clientCredentials` → require `tokenUrl`
- `authorizationCode` → requires both

**`SecurityScheme::setBearerFormat()`** — drop the validation entirely.

**`Contact::toArray()`** — merge vendor extensions, matching the pattern already used by
twelve sibling classes.

**`Paths::fromArray()`, `Responses::fromArray()`** — skip keys beginning with `x-`;
`VendorExtensions::fromArray()` already collects them separately.

### Backward compatibility

One visible behaviour change: `Contact` with `x-` extensions starts emitting fields that
previously vanished. This is a data-loss fix rather than a regression, but it must be called
out in the pull request description.

### Version awareness (later, PR 4)

Today `OpenApi::$openapi` holds a version string that is never inspected. This becomes a
problem with 3.2, where constructs such as `in: querystring` are valid only from 3.2 onward:
without version awareness the library must either accept them unconditionally (losing the
check) or reject them (losing 3.2 support).

Approach, informed by `zircote/swagger-php` (principle only — that project is Apache 2.0,
this one is MIT, so no code is copied):

- A `Contributte\OpenApi\Version` class holding version constants, a supported-versions list,
  and a `versionMatch($version, '3.0.x')` helper with wildcard support.
- A `Contributte\OpenApi\Validator\VersionValidator` that walks a finished `OpenApi` object
  and returns a `list<Problem>` of level plus message.

Version mismatches are reported as warnings, not thrown as exceptions — a library has no
control over the documents handed to it, and refusing to parse is worse than reporting.

This is a standalone validator over the finished object tree. It does not touch any of the
29 existing classes, so its backward-compatibility impact is zero and it can be reviewed
independently. The rejected alternatives were threading a context parameter through all 29
`fromArray()` signatures (large diff, poor merge odds) and adopting swagger-php's versioned
compiler architecture (a rewrite of the library core).

## Testing

Nette Tester, following the existing 18 tests. Each of the five defects gets a test that
**fails against the current code first**, proving it addresses a real problem. The official
OAuth Flow Object example from OAS 3.1.1 is added to `tests/Cases/Schema/examples/` as a
regression fixture.

## Delivery

Feature branches are cut from `upstream/master`, not from the fork's `master`, so pull
requests stay free of fork-local commits such as this document.

| PR | Title | Files | Depends on |
|----|-------|-------|------------|
| 1 | fix: OAuth flow validation contradicts the specification (defects 1–3) | `OAuthFlow.php`, `SecurityScheme.php` | — |
| 2 | fix: specification extensions are dropped or break parsing (defects 4–5) | `Contact.php`, `Paths.php`, `Responses.php` | — |
| 3 | chore: add dependabot and bump `contributte/phpstan` | `.github/dependabot.yml`, `composer.json` | — |
| 4 | feat: OpenAPI version awareness | `Version.php`, `Validator/VersionValidator.php` | — |
| 5+ | feat: OpenAPI 3.2 support, field group per PR | various | 4 |

PR 1 goes first because it carries the strongest argument and reveals how responsive the
maintainer is before more work is invested.

This document is a roadmap covering all five pull requests. Only **PR 1** goes into the
first implementation plan; each later pull request gets its own plan when it is reached.

### OpenAPI 3.2 scope (PR 5+)

3.2.0 was released on 2025-09-23. Missing pieces, to be split across pull requests:

- `OpenApi::$self`
- `Server::name`, `Server::deprecated`
- `Tag::summary`, `Tag::parent`, `Tag::kind`
- `PathItem::additionalOperations` and the `query` HTTP method
- `Parameter` — `querystring` location (currently throws)
- `MediaType::itemSchema`, `MediaType::itemEncoding`
- `SecurityScheme::oauth2MetadataUrl`, `deprecated`, device authorization flow

Two of these are active misbehaviour rather than absence: `Parameter::__construct()` throws
on `in: querystring`, and `PathItem::setOperation()` silently discards unknown methods, so a
`query` operation vanishes from `toArray()` without warning.

XML `nodeType` and all JSON Schema changes need no work: `Schema` is a pass-through over a
plain array, so they round-trip already.

## Out of scope

Explicitly excluded, having been considered and set aside:

- Constructor property promotion, `readonly`, `final`, enums replacing string constants —
  broad mechanical diffs across all 29 classes that would collide with anything in flight and
  are hard to review.
- Raising PHPStan beyond whatever the `contributte/phpstan` bump brings, and replacing
  `mixed[]` with shaped array types.
- A custom exception hierarchy for `fromArray()` input validation.

These may be worth doing later, but not as part of upstream contributions from a fork whose
author the maintainer does not yet know.
