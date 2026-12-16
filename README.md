# Mainline

**One source tree. Multiple release lines.**

Mainline is a release engineering platform for Maven, designed to simplify the development, maintenance and publication of Java software across multiple JDK and framework generations.

## Motivation

Java projects frequently maintain parallel source branches to support different JDK versions, framework generations and dependency ecosystems.

Mainline aims to reduce the engineering overhead associated with maintaining these branches, whilst preserving independent build, verification and publishing lifecycles.

## Objectives

- Multiple compatibility-driven release lines from a shared source tree.
- Independent platform-specific builds and artefacts.
- Consistent dependency and compatibility verification.
- Reproducible builds and software supply chain integrity.
- Release engineering observability.
- Bridging existing Maven 3 infrastructure with emerging Maven 4 capabilities.

## Project status

Mainline is under active development, with its initial public release being prepared.

The next phase will focus on migrating existing open-source build infrastructure and demonstrating the benefits against established Java projects.

## Related work

Mainline builds upon existing open-source contributions and supporting technologies:

- [Maven Flatten Plugin](https://github.com/mojohaus/flatten-maven-plugin)
- [JVM Hotpath](https://github.com/sfkamath/jvm-hotpath)
- [LLM Build Compactor](https://github.com/sfkamath/llm-build-compactor)

## Sponsorship and collaboration

Mainline is currently independently developed and self-funded.

Funding, sponsorship and collaborative opportunities are welcomed to support its public release, real-world adoption and the modernisation of existing Java build infrastructure.

## Availability

Source code, documentation and initial releases will follow.
