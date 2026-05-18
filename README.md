# Minimal reproduction — `typescript-operations` v6 "Unexpected type."

This sandbox follows the layout of
[graphql-code-generator-issue-sandbox-template](https://github.com/dotansimha/graphql-code-generator-issue-sandbox-template):

- `schema.graphql` — your GraphQL schema.
- `document.graphql` — your GraphQL operations (queries, mutations, fragments).
- `codegen.ts` — Codegen configuration.

## What this reproduces

`@graphql-codegen/typescript-operations@6.x` (via
`@graphql-codegen/visitor-plugin-common@7.x`) aborts with

```
TypeError: Unexpected type.
    at SelectionSetToObject.buildSelectionSet
        .../visitor-plugin-common/esm/selection-set-to-object.js:541:27
    at collectGrouped
        .../visitor-plugin-common/esm/selection-set-to-object.js:327:80
    at .../visitor-plugin-common/esm/selection-set-to-object.js:372:25
    at Array.reduce (<anonymous>)
    at SelectionSetToObject._buildGroupedSelections
        .../visitor-plugin-common/esm/selection-set-to-object.js:319:43
```

when a fragment is spread with a **conditional directive** (`@include` /
`@skip` / `@defer`) **and** the spread fragment's top-level selection
set contains an `InlineFragment` (`... on X { ... }`) or a
`FragmentSpread` (`...Other`).

The GraphQL is valid and was handled correctly by `typescript-operations` v5.

## Run it

```bash
pnpm install   # or npm install / yarn install
pnpm generate  # or `npm run generate` — fails with "Unexpected type."
```

## Case matrix

The shipped `document.graphql` is **Case 1** (fails). To see the other
behaviours, edit `document.graphql` to one of the variants below and
re-run `pnpm generate`.

### Case 1 — top-level inline fragments, conditional spread → **FAILS**

(shipped)

```graphql
fragment PublicationFragment on Publication {
  ... on Book     { id title }
  ... on Magazine { id issue }
}
query Library($includeFeatured: Boolean!) {
  library(id: "x") {
    id name
    featured { ...PublicationFragment @include(if: $includeFeatured) }
  }
}
```

### Case 2 — top-level fragment spreads, conditional spread → **FAILS**

```graphql
fragment BookFragment     on Book     { id title }
fragment MagazineFragment on Magazine { id issue }
fragment PublicationFragment on Publication {
  ...BookFragment
  ...MagazineFragment
}
query Library($includeFeatured: Boolean!) {
  library(id: "x") {
    id name
    featured { ...PublicationFragment @include(if: $includeFeatured) }
  }
}
```

### Case 3 — FIELD-only fragment, conditional spread → **OK (control)**

```graphql
fragment PublicationBaseFragment on Publication { __typename }
query Library($includeFeatured: Boolean!) {
  library(id: "x") {
    id name
    featured { ...PublicationBaseFragment @include(if: $includeFeatured) }
  }
}
```

### Case 4 — top-level inline fragments, UNCONDITIONAL spread → **OK**

```graphql
fragment PublicationFragment on Publication {
  ... on Book     { id title }
  ... on Magazine { id issue }
}
query Library {
  library(id: "x") {
    id name
    featured { ...PublicationFragment }
  }
}
```

## Expected behaviour

Same as v5: codegen completes and emits a `LibraryQuery` type whose
`featured` member is a union of the Book / Magazine selection types
plus an empty-object variant covering `$includeFeatured = false`.

```ts
export type LibraryQuery = {
  library: {
    id: string;
    name: string;
    featured:
      | { id: string; title: string }
      | { id: string; issue: number }
      | Record<PropertyKey, never>
      | null;
  } | null;
};
```

## Workaround (until fixed upstream)

Restructure the fragment so its **top-level selection set contains only
FIELD nodes** — split type-narrowing inline fragments into per-type
helper fragments and spread each helper directly at the consumer.

```graphql
fragment PublicationBaseFragment on Publication { __typename }
fragment BookSelectionFragment    on Book     { id title }
fragment MagazineSelectionFragment on Magazine { id issue }

query Library($includeFeatured: Boolean!) {
  library(id: "x") {
    id name
    featured {
      ...PublicationBaseFragment    @include(if: $includeFeatured)
      ...BookSelectionFragment      @include(if: $includeFeatured)
      ...MagazineSelectionFragment  @include(if: $includeFeatured)
    }
  }
}
```

Each helper has only `FIELD` nodes at its top level, so v6's conditional
spread path never trips.

## Root cause (short version)

In `selection-set-to-object.ts` `buildFragmentSpreadsUsage`, only
`FIELD` nodes in the spread fragment's top-level selection set are
wrapped with `fragmentDirectives`; `INLINE_FRAGMENT` and
`FRAGMENT_SPREAD` nodes pass through as raw AST. For a conditional
spread, `_buildGroupedSelections` inlines those raw nodes into
`flattenedSelectionNodes` and feeds the result to `buildSelectionSet`,
which only handles `FIELD`/`DIRECTIVE` for nodes with a `kind` —
anything else hits `throw new TypeError('Unexpected type.')`.

The non-conditional path doesn't trip because it routes
`FragmentSpreadUsage.selectionNodes` through `flattenSelectionSet`
recursively, which correctly expands inline fragments and spreads.

## Versions

- `graphql`: `^16.10.0`
- `@graphql-codegen/cli`: `^7.0.0`
- `@graphql-codegen/typescript-operations`: `^6.0.2`
  (which depends on `@graphql-codegen/visitor-plugin-common@^7.x`)
- Node.js: 20 / 22 / 24 (all reproduce)
