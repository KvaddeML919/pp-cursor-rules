# Payment Platform Cursor Rules Documentation

This directory contains Model Defined Context (`.mdc`) files that provide Cursor AI with project-specific knowledge, standards, and conventions.

## File Organization

Files are numbered to indicate their scope and priority:

- **001-009**: Core project standards and meta-rules
- **010-019**: Language and framework conventions
- **020-029**: Architecture and structure
- **030-039**: Domain and business context
- **040-049**: Security and quality standards
- **050-059**: Testing standards
- **060-079**: Framework-specific patterns (Axon, Task Workers)
- **080-089**: Integration patterns
- **090-099**: API and contract standards
- **100+**: Cross-cutting concerns (Error handling)

## Current Files

### Core Standards (001-009)

- **001_core_project_standards.mdc**
  - Project overview and responsibilities
  - How Cursor should work in this repo
  - High-level layering guidance
  - General coding standards
  - **Applies to**: All files (`alwaysApply: true`)

- **002_architecture_guidelines.mdc**
  - SOLID principles applied to Payment Platform
  - Event Sourcing and CQRS guidelines
  - Incremental improvement philosophy
  - **Applies to**: All Java files (`alwaysApply: true`)

### Language & Framework (010-019)

- **010_java_spring_conventions.mdc**
  - Java 17 and Spring Boot conventions
  - Lombok usage patterns
  - Logging and error handling
  - Testing guidelines
  - **Applies to**: Java source and test files

### Architecture (020-029)

- **020_architecture_layers.mdc**
  - Package roles and responsibilities
  - Allowed dependencies between layers
  - Layer boundary enforcement
  - **Applies to**: Payment Platform Java source files

### Domain Context (030-039)

- **030_domain_context.mdc**
  - Core domain concepts (Transfer, TransferStep, Product, Processor)
  - Transfer lifecycle
  - Key identifiers
  - **Applies to**: Java files, SQL migrations, properties

### Security & Quality (040-049)

- **040_security_pii.mdc**
  - PII and sensitive data handling
  - Card data handling (PCI DSS)
  - ACH data handling
  - Secrets management
  - Logging restrictions
  - **Applies to**: Java source and test files

### Testing (050-059)

- **050_testing_standards.mdc**
  - Testing philosophy and structure
  - Unit vs integration tests
  - Axon test fixtures
  - Mocking best practices
  - Coverage guidelines
  - **Applies to**: Test and source Java files

### Framework Patterns (060-079)

- **060_axon_framework.mdc**
  - Aggregate patterns
  - Saga patterns
  - Command and Event design
  - Event sourcing handlers
  - **Applies to**: Aggregate, Saga, Command, Event files

- **070_task_workers.mdc**
  - Task worker template pattern
  - Instant, Delay, and DLQ tasks
  - Error handling in task workers
  - ACH file processing patterns
  - **Applies to**: Task worker files

### Integration Patterns (080-089)

- **080_integration_modules.mdc**
  - Integration module structure
  - Client patterns
  - Error handling with Either
  - Mock aspect patterns
  - **Applies to**: Integration module files

### API Standards (090-099)

- **090_api_contracts.mdc**
  - API contract philosophy
  - Controller conventions
  - Request validation
  - Response structure
  - Callback contracts
  - Swagger/OpenAPI documentation
  - **Applies to**: API layer Java files

### Cross-Cutting Concerns (100+)

- **100_error_handling.mdc**
  - Vavr Either pattern
  - ResultCode pattern
  - Error handling in different layers
  - Logging errors
  - **Applies to**: All Java files

## How Cursor Uses These Files

1. **Always Applied**: Files with `alwaysApply: true` are loaded for every interaction
2. **Glob Matching**: Files with specific globs are loaded when working on matching files
3. **Precedence**: More specific rules override general rules when conflicts arise
4. **Context Awareness**: Cursor combines multiple relevant files for comprehensive guidance

## Best Practices for Maintaining These Files

1. **Keep them focused**: Each file should cover a specific aspect of the project
2. **Update regularly**: Keep rules in sync with actual codebase patterns
3. **Be specific**: Provide concrete examples and patterns, not just theory
4. **Avoid duplication**: Reference other files instead of repeating content
5. **Use consistent formatting**: Follow the established structure

## Adding New Rules

To add new processor or module-specific rules:

1. Choose appropriate number range
2. Create file: `0XX_descriptive_name.mdc`
3. Add YAML frontmatter with description and globs
4. Write clear, actionable guidelines with examples
5. Test by asking Cursor about the covered area

## Questions or Issues

If you find rules that are:
- Outdated or incorrect
- Missing important patterns
- Conflicting with each other
- Not being applied correctly

Please update the relevant `.mdc` file and notify the team.

---

Last updated: January 2026
Total files: 10
