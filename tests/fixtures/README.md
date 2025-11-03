# Test Fixtures

This directory contains test fixture files used for verifying repository workflows and automation.

## Purpose

Test fixtures in this directory are used for:
- Verifying GitHub webhook functionality
- Testing PR creation and review workflows
- Validating CI/CD pipeline automation
- Agent workflow testing

## File Lifecycle

### Temporary Test Files
Files created for one-time workflow testing should be:
- Clearly marked with their ticket number
- Removed after the associated ticket is closed
- Documented with a cleanup plan in their associated PR

### Permanent Test Files
Files intended for ongoing testing should:
- Have descriptive names indicating their purpose
- Be documented in this README
- Be maintained as the test requirements evolve

## Current Test Files

### test-file-alice.txt
- **Purpose**: Created for ticket S1-3 to verify branch creation and PR workflow
- **Type**: Temporary - demonstration file
- **Created**: 2025-11-03
- **Retention**: Can be removed after S1-3 is closed and workflow is verified
- **Associated Ticket**: S1-3

## Adding New Test Files

When adding new test files:
1. Place them in this directory
2. Update this README with the file's purpose and lifecycle
3. Include the ticket number in the PR description
4. Document whether the file is temporary or permanent

## Cleanup Process

Temporary files should be removed via PR when:
- The associated ticket is closed
- The workflow validation is complete
- The file is no longer needed for reference

Create a follow-up cleanup ticket if immediate removal isn't appropriate.
