---
description: Add test coverage for critical paths
---

Write tests for current project.

Coverage priorities:
1. Happy path — main use case works
2. Error handling — invalid input, missing data
3. Edge cases — empty lists, boundary values
4. Integration — components work together

Framework:
- Python: pytest
- Node.js: jest

Test structure:
```
test_[feature]_[scenario]_[expected_result]
```

Requirements:
- Tests must be able to fail (test real behavior)
- Mock external dependencies only
- Clear assertions with messages
- Setup/teardown for database tests

After writing:
1. Run test suite
2. Show results
3. Fix any broken tests
