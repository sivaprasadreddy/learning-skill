# Concept Tier Classification Guide

Use this reference to calibrate how to assign Basics / Foundational / Advanced labels across different technology categories.

## General Principles

| Tier            | Question to ask                                                                    |
|-----------------|------------------------------------------------------------------------------------|
| 🟢 Basics       | "Would a brand-new learner be lost without this?"                                  |
| 🔵 Foundational | "Does a working developer use this weekly?"                                        |
| 🔴 Advanced     | "Does this require understanding internals, trade-offs, or production experience?" |

When in doubt, err toward 🔵 Foundational. Most concepts that seem "obvious" to experts are actually 🔵 for learners.

---

## By Category

### Programming Languages

| Tier            | Typical concepts                                                                              |
|-----------------|-----------------------------------------------------------------------------------------------|
| 🟢 Basics       | Variables & types, control flow, functions, basic I/O, toolchain setup, modules/packages      |
| 🔵 Foundational | Collections, error handling, closures/lambdas, structs/classes, standard library, testing     |
| 🔴 Advanced     | Concurrency model, memory model, generics, macros/metaprogramming, FFI, performance profiling |

### Web Frameworks

| Tier            | Typical concepts                                                                                  |
|-----------------|---------------------------------------------------------------------------------------------------|
| 🟢 Basics       | Project structure, routing basics, request/response lifecycle, templating or component model      |
| 🔵 Foundational | Middleware/filters, form handling, database integration, session/auth, REST API patterns, testing |
| 🔴 Advanced     | Caching strategies, background jobs, WebSockets, multi-tenancy, security hardening, deployment    |

### DevOps / Infrastructure

| Tier            | Typical concepts                                                                            |
|-----------------|---------------------------------------------------------------------------------------------|
| 🟢 Basics       | Core mental model (what problem it solves), CLI basics, key resource types                  |
| 🔵 Foundational | Resource lifecycle, configuration management, networking basics, access control             |
| 🔴 Advanced     | High availability, scaling strategies, secrets management, observability, disaster recovery |

### Databases

| Tier            | Typical concepts                                                                          |
|-----------------|-------------------------------------------------------------------------------------------|
| 🟢 Basics       | Data model, CRUD operations, basic querying, connecting from application code             |
| 🔵 Foundational | Schema design, indexing, transactions, joins/aggregations, migrations                     |
| 🔴 Advanced     | Query optimization, replication, partitioning, connection pooling, consistency trade-offs |

### APIs / Protocols

| Tier            | Typical concepts                                                               |
|-----------------|--------------------------------------------------------------------------------|
| 🟢 Basics       | What problem it solves, core vocabulary, making your first call                |
| 🔵 Foundational | Schema/contract design, authentication, error handling, tooling ecosystem      |
| 🔴 Advanced     | Performance, versioning strategies, federation/composition, security hardening |

---

## Common Misclassifications to Avoid

- **Don't put "Hello World" as its own concept** — it's part of setup, not a concept.
- **Don't put error handling in Advanced** — it's almost always 🔵 Foundational.
- **Don't put "best practices" as a concept tier** — weave best practices into concept explanations instead.
- **Testing belongs in 🔵 Foundational** for almost every technology — it's not optional.
- **Security basics (input validation, auth) belong in 🔵 Foundational**, not 🔴 Advanced. Deep security hardening and threat modeling are 🔴 Advanced.
