---
name: api-designer
description: Language-agnostic principles for designing libraries and public interfaces (APIs, modules, packages). Use when designing, reviewing, or refactoring a public interface, API surface, library, SDK, or module boundary, or when deciding how callers should interact with code.
---

# Library & Interface Design

Apply these principles when shaping any interface that others depend on: a library, SDK, package, module boundary, service API, or even an internal function meant for wide reuse. The audience is the _caller_, not the implementer.

## Principals

- To design a good API you need to understand the domain. First check for in-repo docs. If you don't fully understand iterate with the user to collect additional constraints.
- Next we want to design the building blocks and how things plug together. Even non-FP languages benefit from this. Focus on designing the interfaces and signatures before doing any implementation.
  - If possible use unimplemented!(), ???, etc. to leave out an implementation.
- Do your best to separate out pure and impure (effectful code) even in non-FP languages.
  - Core logic should be as pure as possible
- KISS. Unnecessary abstraction comes at a cost so we need to penalize complexity when it is not bringing clear value.
- Prefer making the interface **smaller**. You can always add later; you can rarely remove.
- Breaking changes are often fine but should be justified.
- All public interfaces, etc. should have minimal docstrings in the correct style for the language based on the existing codebase. If you are unsure ask what style should be followed.

## Implementation

- The workflow is essentially:
  - Collect understanding of domain and known use cases
  - Propose different interfaces and designs with a stubbed implementation
  - Check ergonomics, testability, various properties
  - Ask user for input on the best candidates
  - Iterate the above until ready
  - Implement with unit tests

## Quick review checklist

When designing or reviewing a new interface or library, check:

- [ ] Do I understand the domain enough? If not iterate with the user until this is clear.
- [ ] Is my design testable? Have we separated impure and pure parts enough to avoid excessive mocking?
- [ ] The design is readable at callsites. The ergnomics are clean and readable for end users.
- [ ] Naming is consistent with the domain model
- [ ] Can a new caller accomplish the common task without reading the source?
- [ ] Is every public symbol necessary? What can be made private?
- [ ] Are names consistent, unambiguous, and idiomatic for the language?
- [ ] Is there exactly one obvious way to do the common thing?
- [ ] Are invalid states/uses prevented by the type system or signature, not just docs?
- [ ] Are defaults safe and the zero-config path correct?
- [ ] Is the error model uniform, documented, and free of leaked internals?
- [ ] Can this evolve without a breaking change (optional params, additive growth)?
- [ ] Are resource ownership, lifecycle, and concurrency expectations explicit?
