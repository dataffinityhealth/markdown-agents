# Complete Ticket Command

## Purpose

Automates the complete development lifecycle for a Jira ticket from analysis through implementation, testing, and final
consolidation. This command orchestrates multiple specialized agents to ensure thorough, test-driven development.

## Prerequisites

- Valid Jira ticket ID (format: PROJECT-123, e.g., LD-7716)
- Access to Jira via MCP tools
- Clean git working directory
- Project follows Laravel/PHP standards with PEST testing

## Process Overview

```
[Setup] → [Analysis] → [Implementation] → [Validation] ↔ [Testing] → [Consolidation] → [Complete]
                           ↑                    ↓
                           └────────────────────┘ (retry loop if incomplete)
```

## Command Usage

Execute: `/complete_ticket {ticket_id}`

---

## Phase 1: Initial Setup

### Step 1.1: Branch Management

1. Check current git branch
2. **IF** current branch name matches `{ticket_id}`: Continue
3. **ELSE**: Create and checkout new branch named `{ticket_id}`

### Step 1.2: Check Existing Work

**Before proceeding**, check if work has already been started:

- **IF** `.claude/workplans/{ticket_id}/documents/initial_workplan.md` exists: Skip to Phase 3 (Implementation)
- **IF** `.claude/workplans/{ticket_id}/documents/status_report_short_*.txt` exists with status "COMPLETE": Skip to
  Phase 5 (Testing)
- **ELSE**: Continue to Phase 2

---

## Phase 2: Analysis

**Agent**: `atlassian-ticket-analyzer`  
**Purpose**: Fetch Jira ticket details and create comprehensive workplan

### Execution

1. Log the current timestamp using bash: `date "+%Y-%m-%d %H:%M:%S"`
2. Call the `atlassian-ticket-analyzer` agent and pass it the ticket ID

### Outputs

- `.claude/workplans/{ticket_id}/documents/initial_workplan.md` - Implementation roadmap
- `.claude/workplans/{ticket_id}/documents/codebase_discovery_report.md` - Existing code analysis

---

## Phase 3: Implementation

**Agent**: `tdd-workplan-executor`  
**Purpose**: Implement features using Test-Driven Development

### Execution

1. Log the current timestamp using bash: `date "+%Y-%m-%d %H:%M:%S"`
2. Call the `tdd-workplan-executor` agent and pass it the ticket ID

### Outputs

- Implementation code following workplan
- Tests in `tests/Feature/{ticket_id}/` directory
- `.claude/workplans/{ticket_id}/documents/initial_checklist.md` - Progress tracking

---

## Phase 4: Validation

**Agent**: `ticket-validation-inspector`  
**Purpose**: Verify implementation meets all Jira requirements

### Execution

1. Log the current timestamp using bash: `date "+%Y-%m-%d %H:%M:%S"`
2. Call the `ticket-validation-inspector` agent and pass it the ticket ID

### Outputs

- `.claude/workplans/{ticket_id}/documents/status_report_{version}.md` - Detailed validation report
- `.claude/workplans/{ticket_id}/documents/status_report_short_{version}.txt` - Status: COMPLETE or INCOMPLETE

### Decision Logic

1. Read latest `status_report_short_{version}.txt`
2. **IF** status = "INCOMPLETE" AND version < 5:
    - Return to Phase 3 (Implementation)
    - Loop continues with incremented version
3. **IF** status = "INCOMPLETE" AND version >= 5:
    - Commit: `git commit -m "{ticket_id}: Ticket incomplete after 5 iterations"`
    - EXIT process
4. **IF** status = "COMPLETE":
    - Continue to Phase 5

---

## Phase 5: Testing

**Agent**: `test-suite-runner`  
**Purpose**: Run all tests and handle failures

### Execution

1. Log the current timestamp using bash: `date "+%Y-%m-%d %H:%M:%S"`
2. Call the `test-suite-runner` agent and pass it the ticket ID

### Outputs

- `.claude/workplans/{ticket_id}/documents/test_report_{version}.txt` - Test results

### Decision Logic

1. Check latest `test_report_{version}.txt`
2. **IF** file is empty/blank, OR the file shows all passing tests: Skip to Phase 7 (all tests passed)
3. **IF** failures exist: Continue to Phase 6

---

## Phase 6: Test Resolution (Conditional)

**Agent**: `test-failure-resolver`  
**Purpose**: Fix failing tests

### Execution

1. Log the current timestamp using bash: `date "+%Y-%m-%d %H:%M:%S"`
2. Call the `test-failure-resolver` agent and pass it the ticket ID

### Loop Control

- After resolution, return to Phase 5
- Maximum 5 iterations (check test_report version)
- **IF** version >= 5 with failures:
    - Commit: `git commit -m "{ticket_id}: Tests failed after implementation"`
    - EXIT process

---

## Phase 7: Post-Testing

Once all tests pass:

### Step 7.1: Commit Success

```bash
git commit -m "{ticket_id}: Tests passed after implementation"
```

---

## Phase 8: Test Consolidation

**Agent**: `test-suite-consolidator`  
**Purpose**: Move tests from temporary location to permanent test suites

### Execution

1. Log the current timestamp using bash: `date "+%Y-%m-%d %H:%M:%S"`
2. Call the `test-suite-consolidator` agent and pass it the ticket ID

### Actions

- Analyzes tests in `tests/Feature/{ticket_id}/`
- Merges into existing test suites or creates new ones
- Removes temporary test directory

---

## Phase 9: Final Commit

```bash
git commit -m "{ticket_id}: Implementation complete - [brief description of work done]"
```

---

## Exit Conditions Summary

The process exits in these scenarios:

1. **Success**: All phases complete, tests pass, final commit made
2. **Validation Failure**: After 5 validation attempts (version >= 5)
3. **Test Failure**: After 5 test fix attempts (version >= 5)
4. **Error**: Any unrecoverable error in agent execution

## Important Notes

- Each agent call should be preceded by a timestamp for tracking
- Version numbers increment on each retry to prevent infinite loops
- All file paths use the pattern: `.claude/workplans/{ticket_id}/documents/`
- Commits are only made at specific checkpoints (or within agents if they have been instructed to do so), never during active development
- The process is designed to be resumable - you can start from where it left off

## Example Execution Flow

For ticket `LD-1234`:

1. Creates/switches to branch `LD-1234`
2. Analyzes Jira ticket and creates workplan
3. Implements features with TDD
4. Validates against requirements
5. Runs tests, fixes any failures
6. Consolidates tests into main test structure
7. Makes final commit with complete implementation
