
# Contributing to ide-core

Thank you for your interest in contributing to ide-core.

ide-core is intended to become a reusable engine foundation for developers building their own IDEs.

Contributions, improvements, bug reports, and thoughtful discussions can help the project evolve.

However, maintaining a useful engine requires more than adding code. Contributions should also consider architecture, maintainability, performance, compatibility, and correctness.

---

## Before Contributing

Before submitting a contribution:

1. Read the project's [README.md](README.md).
2. Read the [LICENSE](LICENSE).
3. Check existing issues and discussions.
4. Understand the existing implementation before making architectural changes.
5. Keep your changes focused and explain their purpose.

Please do not assume that a planned feature is already implemented.

---

## Ways to Contribute

You can contribute through:

- Bug fixes
- Performance improvements
- Documentation improvements
- Error handling
- Buffer management improvements
- Syntax parsing improvements
- Language server management
- Diagnostics and code intelligence
- Execution system improvements
- Testing
- Architecture improvements

Suggestions and discussions are also welcome.

---

## Pull Request Process

Contributions should be submitted through GitHub Pull Requests.

A good Pull Request should:

- Have a clear title.
- Explain what changed.
- Explain why the change is needed.
- Describe important implementation decisions.
- Mention relevant issues.
- Include tests where appropriate.
- Avoid unrelated changes.
- Update documentation when necessary.

Large architectural changes should be discussed before implementation whenever practical.

---

## Code Quality

Please try to follow these principles:

### Keep Changes Focused

A Pull Request should solve a specific problem or introduce a clearly defined feature.

Avoid combining unrelated features and refactoring into one large change.

### Maintainability

Code should be understandable and maintainable.

Avoid unnecessary complexity.

### Error Handling

Handle errors explicitly wherever practical.

Avoid silently ignoring failures.

### Compatibility

Consider whether a change affects existing integrations or public interfaces.

Document important breaking changes.

### Performance

Remember that IDE engines often work with frequently changing documents and potentially large projects.

Avoid introducing unnecessary work into frequently executed operations.

### Security

Do not introduce unsafe execution assumptions.

The current execution system is not sandboxed. Contributions must not describe it as a secure sandbox unless actual isolation is implemented and verified.

---

## Testing

Run the checks relevant to your changes.

For Rust code, useful commands include:

```bash
cargo check
cargo test
```

For formatting:

```bash
cargo fmt -- --check
```

For linting:

```bash
cargo clippy
```

If your changes depend on external tools or language servers, mention which tools were used during testing.

Do not claim that a feature has been tested when it has not been tested.

---

## Contribution Review

Every Pull Request is subject to maintainer review.

The maintainer may:

- Accept the contribution.
- Request changes.
- Ask questions.
- Suggest an alternative implementation.
- Reject the contribution.

Submitting a Pull Request does not guarantee acceptance.

The maintainer is responsible for deciding what becomes part of the official project.

---

## Contributor Credit

Contributors whose work is accepted may be credited in:

- CONTRIBUTORS.md
- Git commit history
- Relevant documentation

Credit is intended to recognize meaningful contributions.

Submitting an issue or Pull Request does not automatically guarantee a contributor listing.

---

## Contribution Rights

ide-core uses the ide-core Community Source License (ICCL) v1.0.

By intentionally submitting a contribution for inclusion in the project, you agree to the contribution terms in Section 6 of the LICENSE.

In particular:

- You retain copyright ownership of your original contribution.
- You grant the project maintainer the rights described in the LICENSE to use, modify, distribute, and sublicense the contribution as part of the project.
- You confirm that you have the legal right to submit the contribution.
- You understand that the maintainer decides whether the contribution is accepted.

Do not submit code that you do not own or do not have permission to contribute.

Do not submit code copied from another project unless its license permits the proposed use and all required conditions are satisfied.

---

## Questions and Discussions

For questions, bug reports, and feature discussions, use the repository's GitHub issue and discussion facilities where available.

Please provide enough information for others to understand the problem.

Useful information includes:

- Operating system
- Rust version
- Relevant tool versions
- Steps to reproduce
- Expected behaviour
- Actual behaviour
- Relevant error messages

---

## Final Note

The goal of ide-core is to provide a useful foundation for developers building their own IDEs.

Contributions should help make the engine more reliable, reusable, maintainable, and easier to integrate.

Thank you for helping improve ide-core.
