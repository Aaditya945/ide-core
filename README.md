
# ide-core

### A General-Purpose IDE Engine Built for IDE Developers

**ide-core** is a Rust-based engine foundation designed to help developers build their own code editors and integrated development environments.

The idea is simple:

> IDE developers should be able to focus on the user interface and user experience without having to build every complicated backend system from scratch.

Instead of independently implementing buffer management, syntax parsing, code intelligence integrations, diagnostics, and execution management, developers can use ide-core as a foundation for these capabilities.

Build your IDE around it. Customize it. Extend it. Give your application its own identity.

---

## Table of Contents

- [Introduction](#introduction)
- [Why ide-core?](#why-ide-core)
- [Project Status](#project-status)
- [Core Capabilities](#core-capabilities)
- [Language Support](#language-support)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Building](#building)
- [Security Considerations](#security-considerations)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Introduction

Building an IDE is more than creating an editor interface.

A complete IDE may need:

- Document and buffer management
- Incremental text updates
- Syntax parsing
- Symbol extraction
- Diagnostics
- Autocomplete
- Hover information
- Go-to-definition
- Reference searching
- Code actions
- Code formatting
- Language server lifecycle management
- Code execution
- Process and terminal management

Implementing all these systems independently can consume a significant amount of development time.

**ide-core aims to provide reusable backend infrastructure for these requirements.**

It is designed as a foundation that IDE developers can integrate into their own applications.

The frontend, interface, workflow, and overall product experience remain under the IDE developer's control.

---

## Why ide-core?

Many code editors and IDEs independently implement similar backend functionality.

This can lead to:

- Repeated engineering work
- Different implementations of common functionality
- Difficult maintenance
- More complicated integrations
- Additional development time

ide-core aims to reduce this duplication by providing a shared engine foundation.

### The intended approach

| IDE Developer | ide-core |
|---|---|
| User interface | Buffer management |
| Editor experience | Syntax parsing |
| Panels and layouts | Symbol extraction |
| Themes | Language server management |
| Project navigation UI | Code intelligence integration |
| User workflows | Execution infrastructure |
| Product-specific features | Backend engine functionality |

This separation allows IDE developers to spend more time building the product experience rather than repeatedly rebuilding common infrastructure.

---

## Project Status

**Development status: Early-stage development**

The first version of ide-core establishes the initial engine foundation.

Some core capabilities are implemented, while others require further development, testing, optimization, and integration work.

The API and internal architecture may change as the project evolves.

ide-core should not yet be considered a fully production-ready replacement for every existing IDE backend.

---

## Core Capabilities

### 1. Buffer Management

ide-core includes text buffer management built around Ropey.

Implemented capabilities include:

- Text buffer handling
- Character-offset-based editing
- Document edit operations
- Line and character statistics
- Edit delta information

Rope-based storage is useful for editor workloads involving documents that change frequently.

### 2. Syntax Parsing

Tree-sitter is used for syntax parsing.

The current implementation supports syntax parsing for multiple programming languages.

It also includes selected symbol extraction.

**Important:** Syntax parsing and symbol extraction are not the same as complete semantic code analysis. Full language understanding is generally provided by language servers or dedicated language-analysis tools.

### 3. Language Server Management

ide-core includes a manager for external Language Server Protocol (LSP) processes.

The LSP manager is designed to handle:

- Language server startup
- Document synchronization
- Server communication
- Diagnostics
- Completion requests
- Hover requests
- Definition requests
- Reference requests
- Code actions
- Rename operations
- Formatting requests
- Idle server shutdown

Language servers are started on demand rather than requiring every server to run continuously.

The current implementation includes an idle timeout of approximately five minutes.

The language servers themselves are external dependencies. They must be installed and available in the environment where ide-core runs.

### 4. Code Checking

The project includes integrations with external tools for basic syntax and code checking.

These tools can identify certain syntax or compilation problems without requiring a complete IDE.

The available checker integrations depend on the language and the corresponding external tool.

### 5. Code Execution

ide-core includes process and execution management using PTY sessions.

A PTY provides a terminal-like environment for communicating with a running process.

The current runner supports several programming languages and uses the corresponding local toolchains.

**Execution is performed through local processes. It is not a sandbox.**

Never use the current runner to execute untrusted code on a machine containing sensitive data.

---

## Language Support

Language support is divided into three different capabilities:

1. Syntax parsing
2. Code checking
3. Code execution

A language appearing in one category does not automatically mean it is supported in every category.

### Syntax Parsing

The current Tree-sitter syntax parsing coverage includes:

| Language | Extensions |
|---|---|
| Python | `.py` |
| JavaScript | `.js`, `.jsx` |
| TypeScript | `.ts`, `.tsx` |
| Java | `.java` |
| C | `.c`, `.h` |
| C++ | `.cpp`, `.cc`, `.hpp` |
| C# | `.cs` |
| Rust | `.rs` |
| Go | `.go` |
| Bash | `.sh`, `.bash` |

### Code Checking

Current checker integrations include:

| Language | Tool |
|---|---|
| Python | `python -m py_compile` |
| JavaScript | `node --check` |
| TypeScript | `tsc --noEmit` |
| TSX | `tsc --noEmit` |
| Java | `javac` |
| C | `gcc -fsyntax-only` |
| C++ | `g++ -fsyntax-only` |
| Rust | `rustc` metadata compilation |
| Go | `go vet` |
| Bash | `bash -n` |

C# syntax parsing is available, but a C# checker is not currently configured.

These integrations require the relevant tools to be installed.

### Code Execution

Current runner integrations include:

| Language | Execution Tool |
|---|---|
| Python | Python |
| JavaScript | Node.js |
| TypeScript | `npx tsx` |
| Java | Java toolchain |
| Go | Go toolchain |
| C | GCC |
| C++ | G++ |
| Rust | Rust compiler |

C#, Bash, JSX, and TSX execution are not currently supported by the runner.

Tool availability and configuration can affect whether an integration works.

### Language Server Integrations

The current LSP manager is designed to launch these external language servers:

| Language | Language Server |
|---|---|
| Python | Pyright |
| JavaScript / TypeScript | typescript-language-server |
| Java | Eclipse JDT Language Server (jdtls) |
| C / C++ | clangd |
| C# | csharp-ls |
| Rust | rust-analyzer |
| Go | gopls |
| Bash | bash-language-server |

These are external programs, not language servers bundled inside ide-core.

---

## Architecture

The general architecture is intended to look like this:

```text
                 IDE APPLICATION
                       |
                       |
              IDE FRONTEND / UI
                       |
                       |
                  IDE INTEGRATION
                       |
                       |
                    IDE-CORE
                       |
        +--------------+--------------+
        |              |              |
        |              |              |
   BUFFER SYSTEM   SYNTAX ENGINE   LSP MANAGER
        |              |              |
        |              |              |
      Ropey        Tree-sitter    External LSPs
                                      |
                               +------+------+
                               |      |      |
                              LSP    LSP    LSP
                               |
                               |
                         CODE INTELLIGENCE


                 EXECUTION SYSTEM
                       |
                       |
                 PTY / PROCESSES
                       |
                       |
                LOCAL TOOLCHAINS
```

This is a conceptual view of the architecture, not a claim that every subsystem is fully independent or production-ready.

---

## How It Works

### Buffer Management

When an editor document changes, the IDE can send the relevant edit information to the engine.

The buffer system manages the document and its changes.

### Syntax Parsing

The syntax subsystem uses Tree-sitter to parse supported source files.

It can also extract selected symbols from the parsed syntax structure.

### Language Server Management

When language intelligence is needed, ide-core manages communication with the relevant external language server.

The language server can provide features such as:

- Autocomplete
- Diagnostics
- Hover information
- Go-to-definition
- Reference searching
- Code actions
- Rename
- Formatting

The exact capabilities depend on the language server.

### Code Execution

The runner starts local processes through the configured toolchains.

PTY sessions allow communication with processes that need terminal interaction.

Execution is not isolated from the host operating system.

---

## Requirements

The following requirements depend on which parts of ide-core you intend to use.

- Rust toolchain and Cargo
- Operating-system support for the required process functionality
- Relevant language toolchains for checking or execution
- External language servers for LSP functionality
- Required dependencies available in the environment

Examples of external tools include:

- Python
- Node.js
- TypeScript compiler
- Java Development Kit
- GCC
- G++
- Rust compiler
- Go
- Pyright
- clangd
- rust-analyzer
- gopls

You do not need every external tool to build the entire project. You need the tools relevant to the integrations you intend to use.

---

## Building

Clone the repository:

```bash
git clone https://github.com/Aaditya945/ide-core.git
```

Enter the project directory:

```bash
cd ide-core
```

Build using Cargo:

```bash
cargo build
```

For an optimized build:

```bash
cargo build --release
```

Run the configured test suite:

```bash
cargo test
```

The exact integration and execution method depends on the available targets and public interfaces in the current repository version.

---

## Communication Protocol

The current implementation uses a line-oriented JSON request protocol.

A request follows this general structure:

```json
{
  "id": 1,
  "method": "method_name",
  "params": {}
}
```

The exact methods and parameter structures depend on the implementation.

The protocol also supports asynchronous events.

This example describes the general request shape. It is not a complete API reference.

---

## Security Considerations

Security is important for any application that works with source code and external processes.

**The current execution system does not provide sandbox isolation.**

It launches local processes using the host environment and its permissions.

This means executed code may have access to resources available to the user running it.

IDE developers integrating ide-core should consider implementing suitable isolation and permission controls before allowing users to execute untrusted code.

Do not assume that running code through ide-core makes it safe.

---

## Limitations

The current implementation has limitations.

- The engine is still evolving.
- Syntax parsing does not provide complete semantic analysis.
- Language intelligence depends on external language servers.
- External tools must be installed separately.
- Some language integrations do not cover every capability.
- The runner does not support every parsed language.
- Code execution is not sandboxed.
- Public interfaces may change during development.
- Production use requires additional testing and security work.

The project aims to grow into a more complete reusable IDE engine over time.

---

## Roadmap

Planned areas of development include:

- Improving the general engine architecture
- Expanding language support
- Improving buffer and document management
- Improving syntax and symbol handling
- Strengthening language server lifecycle management
- Better diagnostics and event handling
- Improved process management
- More execution integrations
- Better integration documentation
- Testing and performance improvements
- More robust error handling
- Security and isolation improvements

This roadmap is subject to change.

---

## Contributing

Contributions are welcome through GitHub Pull Requests.

Before submitting a contribution, read:

[CONTRIBUTING.md](CONTRIBUTING.md)

All contributions are reviewed before being merged.

Submitting a Pull Request does not guarantee acceptance.

Contributors whose work is accepted may be credited in:

[CONTRIBUTORS.md](CONTRIBUTORS.md)

---

## License

ide-core is distributed under the:

**ide-core Community Source License (ICCL) v1.0**

This is a custom source-available license.

It permits personal, educational, research, and commercial use, including modifying ide-core and integrating it into a larger commercial IDE or software product.

Selling a complete IDE that integrates ide-core is permitted under the license, subject to its conditions.

Selling or distributing ide-core itself as a separate standalone engine, library, or product requires written permission.

Read the complete [LICENSE](LICENSE) before using or distributing the project.

---

## Acknowledgements

ide-core builds upon the work of the developers and communities behind its third-party dependencies and tools.

Their original licenses and notices remain applicable to their respective components.

---

## Author

**Aaditya945**

GitHub: https://github.com/Aaditya945

Repository: https://github.com/Aaditya945/ide-core

---

*Built as a foundation for developers who want to create their own IDEs.*
