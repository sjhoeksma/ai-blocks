# Project Context

## Purpose
This project is a specification-driven development framework for creating and managing software specifications using OpenSpec conventions. It provides tools and processes for defining, proposing, implementing, and archiving software changes in a structured way.

## Tech Stack
- OpenSpec framework for specification management
- TypeScript for type safety
- Bun for runtime environment
- Zod for schema validation

## Project Conventions

### Code Style
- Follow OpenSpec conventions and patterns as defined in the project documentation
- Use kebab-case for change IDs and file names
- Maintain clear, descriptive naming for capabilities and requirements
- Use semantic versioning for specifications

### Architecture Patterns
- Specification-driven development (Spec-First approach)
- Change proposals with deltas for modifications
- Capability-based organization of specifications
- Clear separation between proposed changes and implemented specs

### Testing Strategy
- Test specification validity using OpenSpec validation tools
- Ensure all requirements have at least one scenario
- Validate that changes follow the required format (ADDED/MODIFIED/REMOVED)
- Verify proper formatting of scenarios with #### headers

### Git Workflow
- Use OpenSpec CLI commands for managing changes: `openspec list`, `openspec show`, `openspec validate`
- Create change proposals in `openspec/changes/[change-id]/` directory structure
- Archive completed changes to `openspec/changes/archive/`
- Follow the three-stage workflow: Create Changes → Implement Changes → Archive Changes

## Domain Context
This project operates in the domain of specification-driven software development, where specifications serve as the source of truth for what should be built. It's designed to help teams maintain clear documentation of their software requirements and changes.

## Important Constraints
- All changes must follow the OpenSpec format and conventions
- Every requirement must have at least one scenario with proper formatting (#### Scenario:)
- Changes must be validated using the OpenSpec validation tools before approval
- Only use standard OpenSpec CLI commands for project management

## External Dependencies
- @opencode-ai/plugin: Core OpenSpec plugin for development tools
- @opencode-ai/sdk: SDK for OpenSpec client/server functionality
- zod: Schema validation library used in the framework
