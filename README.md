# S26_MA170_LAB4

Vibe Coding Mini Project (TDD + 4+ Commits)

Goal: Build a small Python project by directing an AI Agent (e.g., Google Jules, Codex Web, or local agents) to practice:

Agent-led TDD (Red → Green → Refactor)

Git Commit Discipline (4+ meaningful phases)

Final Review (Human-in-the-loop verification)

## Project Requirements

Build a simple Python project that has:

One User-Visible Feature: (CLI tool, physics simulation, mini-game, etc. Be creative, no restriction.)

Automated Tests: Let the Agent write and run pytest.

Reproducibility: A grader should be able to run your demo using a single command.

## The Vibe Coding Workflow

You are the "Director." The Agent is the "Cutter." You must prompt the Agent through these four distinct Git commit phases:

 - Phase 1: Scaffold (Commit #1)

Prompt the Agent to create the project structure (src/, tests/, pyproject.toml). No logic yet.

 - Phase 2: Tests / RED (Commit #2)

Prompt the Agent to write a failing test for your feature. Verify that the test fails.

 - Phase 3: Implementation / GREEN (Commit #3)

Prompt the Agent to implement the feature logic until all tests pass.

 - Phase 4: Final Review (Commit #4)

Prompt the Agent to polish the README, clean up comments, and fix any bugs found during your demo.

## Human "Final Review"

While the Agent writes the code, you are responsible for the final check. Before your last commit, you must verify:

[ ] Tests Pass: The Agent confirms pytest is green.

[ ] Demo Works: You ran the demo command on your machine and it worked.

[ ] Clean Diff: You skimmed the final code changes and removed junk (e.g., "hallucinated" comments or unused files).

[ ] Copy-Paste README: Your README contains the exact commands a grader needs to run your project.

Do extra fix as needed.

## Recommended Structure

```
your-repo/
├── README.md           # Instructions & Demo commands
├── pyproject.toml      # Dependencies (pytest, etc.)
├── src/
│   └── your_package/   # Core logic
└── tests/
    └── test_feature.py # Agent-generated tests
```

## Quick Ideas

 - Idea 1: Bouncing Ball. Simulate gravity/bouncing math. Test: Does velocity flip when hitting the floor?

 - Idea 2: Mini CLI. A unit converter or todo list. Test: Does input X return output Y?

## Submission

Directly to GitHub Classroom commit history showing the 4 phases above.
