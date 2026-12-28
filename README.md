# Flat TOML factors in tox

The regression uses tox's own CLI test harness. The two cases check the exit status and exact handled error for booleans and integers. Only the regression test was applied to the base revision. Both revisions also ran three separate CLI controls, including quoted strings and a nested invalid group.

Use a checkout with release tags so hatch-vcs resolves the package version. I used Python 3.15 on macOS arm64 with the test dependency group and completion extra installed. In a clean worktree for each revision, run the setup, regression command and controls in plan.json with the test environment on PATH. Run the suite on the candidate. Absolute local paths are shortened in the test logs. The suite result excludes the two skipped cases.
