---
source_path: "/en/graphql/reference/code-scanning"
title: "Code scanning"
intro: "Reference documentation for GraphQL schema types in the Code scanning category."
product: "GraphQL API"
document_type: "article"
breadcrumbs:
  - title: "GraphQL API"
    href: "/en/graphql"
  - title: "Reference"
    href: "/en/graphql/reference"
  - title: "Code scanning"
    href: "/en/graphql/reference/code-scanning"
---

# Code scanning

Reference documentation for GraphQL schema types in the Code scanning category.

## CodeQualityParameters - object

Choose which severity levels of code quality findings block pull request merges.
When Code Quality is enabled, merges wait for analysis to finish, and findings
at or above the selected severity must be fixed or dismissed. If Code Quality
isn't enabled on the repository, this rule has no effect.

### Fields for `CodeQualityParameters`

* `severity` (CodeQualitySeverity!): The lowest severity of code quality findings that must be fixed or dismissed
before merging. "All" also includes findings without a severity.

## CodeQualityParametersInput - input object

Choose which severity levels of code quality findings block pull request merges.
When Code Quality is enabled, merges wait for analysis to finish, and findings
at or above the selected severity must be fixed or dismissed. If Code Quality
isn't enabled on the repository, this rule has no effect.

### Input fields for `CodeQualityParametersInput`

* `severity` (CodeQualitySeverity!): The lowest severity of code quality findings that must be fixed or dismissed
before merging. "All" also includes findings without a severity.

## CodeQualitySeverity - enum

The lowest severity of code quality findings that must be fixed or dismissed
before merging. "All" also includes findings without a severity.

### Values for `CodeQualitySeverity`

* `ALL`: All.
* `ERRORS`: Errors.
* `NOTES`: Notes and higher.
* `WARNINGS`: Warnings and higher.
