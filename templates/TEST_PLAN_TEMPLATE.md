# Test Plan: [Feature / Release / Subsystem Name]

- **Author**: [Author Name / Handle]
- **Date**: [YYYY-MM-DD]
- **Target Version / Milestone**: [vX.Y.Z]
- **Status**: [Draft | Approved | Executed | Passed]

---

## 1. Scope & Test Objectives
Define what is being tested and the quality goals (e.g. every command in the README works).

### In Scope
- [Feature 1]
- [Feature 2]
- [Failure recovery & edge cases]

### Out of Scope
- [Explicitly excluded areas]

---

## 2. Test Strategy & Matrix

| Test Level | Harness / Framework | Target Coverage | Execution Frequency |
|---|---|---|---|
| **Unit Tests** | Vitest / Node Test Runner | [Target] | Every PR / commit |
| **Integration Tests** | Supertest / Vitest / Testcontainers | All API & DB flows | Every PR / commit |
| **Fuzz / Property Tests** | fast-check | [Target] | CI nightly / PR gate |
| **Performance Benchmarks** | Custom benchmark suites | [Target] | Release candidate |
| **E2E Smoke Tests** | Playwright | Core user journey | Pre-merge & deploy |

---

## 3. Test Cases & Scenarios

### Scenario A: Happy Path
- **Description**: [Normal expected user flow]
- **Inputs**: [Given inputs]
- **Expected Results**: [Expected status, payload, side-effects]

### Scenario B: Boundary & Stress Limits
- **Description**: [Upper bounds, concurrent load, max connections, memory limits]
- **Inputs**: [Payloads at or exceeding max size]
- **Expected Results**: [Graceful rejection with correct error codes, zero process crash]

### Scenario C: Fault Injection & Recovery
- **Description**: [Network drop, server restart, corrupted data file]
- **Inputs**: [Simulated kill -9 or truncated AOF/RDB file]
- **Expected Results**: [Clean replay, automatic checksum verification, state recovery]

---

## 4. Acceptance Criteria & Pass/Fail Gates
- [ ] 100% of automated tests pass in CI.
- [ ] Coverage target above is met, if one was set.
- [ ] Zero high/critical security vulnerabilities.
- [ ] Sign-off from CODEOWNERS.
