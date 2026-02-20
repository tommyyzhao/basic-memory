# Agentic TDD Capability Evaluation

**Date:** 2026-02-20
**Evaluator:** Claude Opus 4.6
**Target:** 99% agent-driven test-driven greenfield backend/API development

## Current State: ~80-85% Agent-Driven TDD Ready

This codebase has unusually strong foundations for agent-driven development. But there are
specific, identifiable gaps between where it is and the 99% target.

---

## What's Genuinely Strong

### 1. `just fast-check` is the right primitive

The `lint → format → typecheck → testmon → smoke` pipeline in a single command is exactly the
agentic inner-loop an LLM needs. The inclusion of pytest-testmon (only re-running impacted tests)
is the correct design choice for tight feedback loops.

### 2. The fixture hierarchy is well-layered

`tests/conftest.py` provides a clean dependency chain:
`engine_factory → session_maker → repositories → services → test data`. The dual-backend
(SQLite + Postgres via testcontainers) fixture design transparently switches the underlying
database without test-specific logic.

### 3. The architecture documentation is agent-consumable

`docs/ARCHITECTURE.md` describes the Tool → Client → API → Service → Repository flow with
concrete code examples. The CLAUDE.md documents patterns to follow and anti-patterns to avoid.
The "do this, not that" format is what agents need.

### 4. Claude Code integration creates an outer verification loop

`claude-code-review.yml` runs automated PR review against a detailed checklist. This is a
genuine two-agent verification pattern (coding agent + review agent).

### 5. `just doctor` provides end-to-end smoke testing

Running in an isolated temp HOME, this validates the full file ↔ DB round-trip.

---

## What's Actually Weak

### 1. No TDD Protocol in AGENTS.md (Largest Gap)

The AGENTS.md says "Coverage must stay at 100%" and "Write tests for new code." This is a
coverage instruction, not a TDD instruction. There is no red-green-refactor cycle documented.

**Recommendation:** Add an explicit TDD protocol:
```
### TDD Protocol (Required for all new features)
1. Write a failing test that describes the expected behavior
2. Run `just fast-check` — confirm the test FAILS (red)
3. Write the minimum implementation to pass
4. Run `just fast-check` — confirm all tests PASS (green)
5. Refactor if needed, re-run `just fast-check`
6. Repeat for the next behavior
```

### 2. Coverage Enforcement Has No Teeth in CI

`pyproject.toml` has no `--cov-fail-under` threshold. The coverage job only runs on push
to `main`, not on PRs. The `coverage.run` config omits 7 modules including the entire CLI.

**Recommendation:** Add `fail_under = 95` (or higher) to `[tool.coverage.report]` and run
coverage checks on PRs.

### 3. No Test Categorization Guidance

When adding a new MCP tool, should the agent write a unit test, integration test, or both?
When adding a new repository method, is a unit test sufficient?

**Recommendation:** Add a decision tree in AGENTS.md:
- New repository method → unit test in `tests/repository/`
- New service method → unit test in `tests/services/`
- New MCP tool → unit test in `tests/mcp/` + integration test in `test-int/mcp/`
- New API endpoint → integration test in `test-int/`
- Bug fix → regression test at the appropriate level

### 4. No Pre-Commit Hooks or Session-Start Hooks

`.claude/settings.json` has no hooks. Quality gates only run if the agent remembers to call
`just fast-check`. No `.pre-commit-config.yaml` exists.

**Recommendation:** Add a session-start hook that verifies environment setup and a pre-commit
hook that runs `just fix && just format && just typecheck`.

### 5. Spec-to-Test Connection is Manual

Specs have a "How to Evaluate" section but no structural connection to test files.

**Recommendation:** Spec templates should include explicit test file paths and acceptance
test function names.

### 6. Async Testing Strict Mode is a Footgun

`asyncio_mode = "strict"` means every async test needs `@pytest.mark.asyncio`. If an agent
forgets the decorator, the test silently passes without running async code.

**Recommendation:** Switch to `asyncio_mode = "auto"` to eliminate this failure mode.

### 7. No Test Factories or Builders

No general-purpose factory pattern for creating test entities with custom attributes.

**Recommendation:** Add a simple builder or factory module in `tests/factories.py`.

### 8. No Snapshot Testing for Markdown Parsing

The markdown parsing pipeline has no snapshot tests to verify "this input produces this
exact output."

**Recommendation:** Add pytest-snapshot or syrupy for parser output regression testing.

---

## Gap Assessment

| Dimension | Current | 99% Target | Gap Size |
|---|---|---|---|
| TDD protocol | Coverage-oriented | Red-green-refactor enforced | **Large** |
| Coverage enforcement | Aspirational 100% | CI-enforced threshold | **Medium** |
| Test categorization | Implicit | Explicit decision tree | **Medium** |
| Quality gate automation | Manual invocation | Pre-commit hooks | **Medium** |
| Spec-to-test connection | Manual reading | Structured acceptance criteria | **Medium** |
| Async test safety | Strict mode (footgun) | Auto mode | **Small** |
| Test data creation | Manual fixtures | Factory/builder patterns | **Small** |
| Snapshot testing | None | For parser/renderer output | **Small** |

---

## Bottom Line

This codebase is built for AI-human collaborative development, and it shows. The layered
architecture, comprehensive documentation, fast feedback loop, and CI integration are well
above average. But it's built for a workflow where a human reviews and commits, with the
agent as a powerful assistant.

The gap to 99% agent-driven TDD is specifically in the *autonomous verification* layer:
enforced TDD protocols, automated quality gates that don't require the agent to remember
to run them, and structural connections between specs and tests.

The tooling is there; the guardrails need to be made mandatory rather than advisory.
