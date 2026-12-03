<div align="center">

# ONE

**Voice interfaces. Language understanding. Efficient execution.**

An open-source initiative exploring how voice-driven software can interpret user intent and interact with desktop systems.

[Main project](https://github.com/one-assist/One) · [Classifier](https://github.com/one-assist/One-classifier) · [Roadmap & discussions](https://github.com/one-assist/One/issues)

</div>

---

## Projects

| Project | Focus | Stack |
| :--- | :--- | :--- |
| [**ONE**](https://github.com/one-assist/One) | Desktop voice assistant with local speech transcription, intent classification, command parsing and system integrations. | Python · Slint · SQLite |
| [**One-classifier**](https://github.com/one-assist/One-classifier) | Experimental native classification engine focused on frequency-based feature extraction and efficient classification. | C++ · CMake |

## How ONE works

```mermaid
flowchart LR
    A[Voice input] --> B[Speech recognition]
    B --> C[Intent classification]
    C --> D[Lexer and parser]
    D --> E[Command execution]
    E --> F[Voice and UI feedback]
```

ONE combines local speech recognition with a structured command-processing pipeline. Its desktop interface is built with Slint, while SQLite manages tasks and command history. Optional integrations extend its capabilities to external services.

The assistant is currently developed and tested on Linux. One-classifier is maintained as a separate project, with potential for future integration.

## Engineering focus

- **Modularity:** separate audio, language processing, execution and presentation.
- **Efficiency:** prioritize lightweight processing and evaluate native implementations where appropriate.
- **Local-first design:** retain local capabilities while allowing optional external integrations.
- **Maintainability:** favor explicit interfaces, automated testing and clear documentation.

## Future direction

We are exploring a provider-independent language understanding architecture that could support the existing classifier, local language models and remote AI providers through a common interface.

This is a research and design direction, not a currently available feature. See [issue #26](https://github.com/one-assist/One/issues/26) for the proposal.

## Get involved

Explore the [documentation](https://github.com/one-assist/One/tree/main/docs), read the [contribution guide](https://github.com/one-assist/One/blob/main/CONTRIBUTING.md), or share an idea through the [issue tracker](https://github.com/one-assist/One/issues).

Refer to each repository for its licensing and development instructions.

---

<div align="center">

**ONE** · Open-source development and experimentation

</div>
