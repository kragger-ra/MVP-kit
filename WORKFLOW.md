# Project Development Workflow

## Philosophy

Build real products. Ship working software. Iterate based on feedback.

---

## Phase 1: Plan (5-10 min)

**Goal:** Understand problem before writing code.

```
/plan [project description]
```

Output:
- Clear problem statement
- MVP scope (3-4 features max)
- Technical decisions
- File structure

**Rule:** If you can't explain MVP in one sentence, scope is too big.

---

## Phase 2: Build MVP (30-45 min)

**Goal:** Working software that solves core problem.

```
/mvp [description from plan]
```

MVP checklist:
- [ ] Core feature works
- [ ] User can complete main workflow
- [ ] No crashes on happy path
- [ ] Can demo to someone

**Rule:** Perfect is the enemy of shipped.

---

## Phase 3: Iterate (15-30 min per feature)

**Goal:** Add value based on real needs.

```
/feature [specific feature]
/db [what to persist]
/api [resource to expose]
/ui (for web apps)
```

Iteration priorities:
1. Data persistence (users expect data to survive restart)
2. Error handling (users will do unexpected things)
3. UI polish (users judge by appearance)
4. Additional features (only if core is solid)

**Rule:** Each iteration must leave app in working state.

---

## Phase 4: Quality (15-20 min)

**Goal:** Production-ready code.

```
/tests
/refactor [area]
```

Quality checklist:
- [ ] Critical paths have tests
- [ ] No obvious bugs
- [ ] Code is readable
- [ ] No hardcoded secrets

**Rule:** If you're afraid to change it, add tests first.

---

## Phase 5: Ship (10 min)

**Goal:** Ready for handoff or deployment.

```
/readme
/deploy [platform]
/commit "feat: complete MVP"
```

Ship checklist:
- [ ] README explains how to run
- [ ] Dependencies documented
- [ ] Works on clean machine
- [ ] Git history is clean

**Rule:** Documentation is for future you (or your team).

---

## Time Allocation

For a 2-hour project:

| Phase | Time | Outcome |
|-------|------|---------|
| Plan | 10 min | Clear scope |
| MVP | 45 min | Working core |
| Iterate | 40 min | 2-3 features |
| Quality | 15 min | Tests + refactor |
| Ship | 10 min | Documented + deployable |

---

## Commands Reference

| Command | When to use |
|---------|-------------|
| `/plan` | Starting new project |
| `/mvp` | Building first version |
| `/feature` | Adding functionality |
| `/db` | Adding persistence |
| `/api` | Exposing REST endpoints |
| `/ui` | Styling web interface |
| `/tests` | Adding test coverage |
| `/refactor` | Improving code quality |
| `/fix` | Debugging issues |
| `/readme` | Documenting project |
| `/deploy` | Preparing for production |
| `/commit` | Saving progress |

---

## Anti-patterns

❌ Planning for hours without code
❌ Building features nobody needs
❌ Refactoring before shipping
❌ Perfect code that doesn't run
❌ Skipping tests for "simple" code

---

## Mindset

You're building something real. Someone will use this.
Ship early, learn fast, improve continuously.
