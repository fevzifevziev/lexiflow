# LexiFlow

**A personalized English learning platform built around vocabulary
discovery through reading.**

LexiFlow helps learners build and expand a personal English vocabulary
by reading real texts, discovering unfamiliar words in context, and
tracking their knowledge over time.

> **Project status:** Early development / planning. Features and
> architecture described below are planned unless explicitly marked as
> implemented.

## Table of contents

-   [Vision](#vision)
-   [How it works](#how-it-works)
-   [Core principles](#core-principles)
-   [MVP scope](#mvp-scope)
-   [Planned technology stack](#planned-technology-stack)
-   [Architecture](#architecture)
-   [Repository structure](#repository-structure)
-   [Getting started](#getting-started)
-   [Development workflow](#development-workflow)
-   [Roadmap](#roadmap)
-   [Documentation](#documentation)
-   [Contributing](#contributing)
-   [License](#license)

## Vision

Traditional vocabulary learning often separates words from the
situations in which they are used. LexiFlow takes a context-first
approach: learners collect words they do not know, find suitable reading
material, and learn those words while interacting with authentic text.

The long-term goal is to create a personal, continuously evolving
vocabulary system that supports reading, discovery, review, and
measurable progress.

## How it works

The planned learning flow:

1.  **Build a personal vocabulary.** Add unfamiliar English words
    individually or in batches. The learner does not need to know their
    translations in advance.
2.  **Enrich vocabulary entries.** The system processes words,
    identifies useful linguistic information, and retrieves
    translations.
3.  **Find relevant texts.** LexiFlow searches supported content sources
    for articles containing vocabulary from the learner's collection.
4.  **Read in context.** The learner reads an article and interacts with
    individual word occurrences.
5.  **Record knowledge.** The learner indicates whether a word is known
    or still needs attention.
6.  **Keep learning over time.** Vocabulary history is retained so that
    words can be revisited rather than disappearing from the personal
    dictionary.

The key interaction is **Discovery Mode**: learners encounter and assess
words directly inside reading material.

## Core principles

-   **Context matters.** A word should be learned in the sentence and
    article where it appears.
-   **The personal dictionary is persistent.** Marking a word as known
    should not automatically delete it.
-   **An occurrence is not knowledge.** Finding a word in an article
    does not mean the learner knows it.
-   **Word forms matter.** Search and reading experiences should account
    for lemmas, inflections, parts of speech, and ambiguous meanings.
-   **Learners remain in control.** Knowledge assessments are based on
    learner interaction, not merely on automated detection.
-   **Designed to grow.** The architecture should support additional
    content providers and spaced-repetition capabilities in later
    releases.

## MVP scope

The initial release is planned to focus on the following capabilities:

-   User accounts and personal vocabulary.
-   Individual and bulk word entry.
-   Vocabulary deduplication and linguistic normalization.
-   Translation enrichment using a hybrid local/external approach.
-   English Wikipedia as the initial content source.
-   Article processing, sentence segmentation, and word-occurrence
    indexing.
-   Two vocabulary search strategies:
    -   `ANY_MATCH` --- find content containing at least one target
        vocabulary item.
    -   `MAXIMUM_COVERAGE` --- prioritize content that covers the
        largest portion of the learner's target vocabulary.
-   Reading interface with word-level interaction.
-   Discovery Mode and recording learner assessments.
-   Tests, basic observability, and deployment foundations.

The exact scope and detailed acceptance criteria will be maintained in
the project documentation.

## Planned technology stack

The following stack is the current architectural direction and may be
refined during implementation.

  Area                    Planned technology
  ----------------------- -----------------------------------------
  Frontend                React, TypeScript, Vite
  UI styling              Tailwind CSS
  Backend                 Python, FastAPI, Pydantic
  Database                PostgreSQL
  ORM and migrations      SQLAlchemy, Alembic
  Background processing   Redis and Celery, subject to validation
  NLP                     spaCy and supporting NLP libraries
  API style               REST with OpenAPI
  Frontend testing        Vitest, React Testing Library
  Backend testing         Pytest
  End-to-end testing      Playwright
  CI                      GitHub Actions
  Local infrastructure    Docker Compose

### Architecture approach

LexiFlow is planned as a **modular monolith** for the initial versions.

This keeps deployment and development straightforward while preserving
clear boundaries between product domains. A distributed microservice
architecture is not a goal for the MVP.

Potential domain modules include:

-   Identity and users
-   Vocabulary
-   Translation and enrichment
-   Content providers and ingestion
-   NLP and text processing
-   Search and matching
-   Reader and discovery interactions
-   Learning history

## Repository structure

The repository is expected to evolve toward the following monorepo
layout:

``` text
lexiflow/
├── apps/
│   ├── web/                  # React + TypeScript frontend
│   └── api/                  # FastAPI backend
├── packages/
│   └── contracts/            # Shared API contracts and schemas
├── infrastructure/
│   └── docker/
├── docs/
│   ├── product/
│   ├── architecture/
│   └── adr/                  # Architecture Decision Records
├── scripts/
├── tests/
├── .github/
│   └── workflows/            # GitHub Actions
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

This is a target structure; directories will be added as the
corresponding implementation work begins.

## Getting started

The project is currently in its setup/planning phase. Installation and
run commands will be added once the initial application skeleton is in
place.

### Prerequisites (planned)

-   Git
-   Docker and Docker Compose
-   Python (version to be pinned in the project configuration)
-   Node.js (version to be pinned in the project configuration)
-   npm or the package manager selected for the frontend

### Setup

Setup instructions will be documented here when the first working
version of the repository is available.

Do not commit secrets or local environment files. Use `.env.example` as
the template for documenting required configuration variables.

## Development workflow

The project uses GitHub as its planned source-control and collaboration
platform.

Suggested branch conventions:

-   `main` --- stable integration branch.
-   `feature/<short-description>` --- new functionality.
-   `bugfix/<short-description>` --- bug fixes.
-   `docs/<short-description>` --- documentation-only changes.

A typical change should:

1.  Be made on a dedicated branch.
2.  Include relevant tests and documentation.
3.  Pass the configured linting, type-checking, test, and build checks.
4.  Be reviewed before merging into `main`.

The exact branch protection and pull-request rules will be configured
with the initial CI setup.

## Roadmap

The roadmap is indicative and will be refined as requirements and
implementation details are validated.

  -----------------------------------------------------------------------
  Phase                               Focus
  ----------------------------------- -----------------------------------
  0\. Product and architecture        Confirm learning model, Discovery
                                      Mode rules, data model, API
                                      contracts, and MVP acceptance
                                      criteria

  1\. Foundation                      Repository structure, development
                                      toolchain, Docker Compose, API and
                                      frontend skeletons, CI

  2\. Vocabulary and NLP              Word entry, bulk import,
                                      deduplication, linguistic
                                      normalization, translation
                                      enrichment

  3\. Content and indexing            Content-provider interface,
                                      Wikipedia ingestion, text
                                      processing, sentence and occurrence
                                      indexing

  4\. Search                          `ANY_MATCH`, `MAXIMUM_COVERAGE`,
                                      ranking, and contextual results

  5\. Reader and Discovery            Reading UI, word-level
                                      interactions, learner assessments,
                                      and learning-event history

  6\. MVP hardening                   Security, testing, observability,
                                      UX refinement, and deployment
  -----------------------------------------------------------------------

### Possible future releases

-   Spaced repetition and an FSRS-based review scheduler.
-   Additional content providers.
-   Semantic search and vector representations (for example, pgvector).
-   Context-aware explanations and recommendations.
-   Knowledge Map and learning analytics.
-   Mobile experience.

## Documentation

Project documentation will live in the `docs/` directory.

Planned documentation areas:

-   Product requirements and user flows.
-   System architecture and domain boundaries.
-   Entity-relationship diagrams and state-transition diagrams.
-   API contracts.
-   Architecture Decision Records (ADRs).
-   Development and deployment guides.

## Contributing

Contribution guidelines will be added when the development workflow and
repository policies are established.

For now, keep changes focused, document important architectural
decisions, and avoid introducing infrastructure or dependencies without
a clear need.

## License

No license has been selected yet. Until a license is added to the
repository, all rights are reserved by the copyright holder.
