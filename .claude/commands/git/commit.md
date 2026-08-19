# git commit
현재 변경사항을 분석한 뒤, 아래 규칙에 따라 Git Commit을 수행한다.

## 작업 절차
1. `git status` 및 Staged/Unstaged 변경사항을 분석한다.
2. 변경 내용을 기반으로 적절한 Commit Prefix를 선택한다.
3. 아래 형식으로 Commit Message $ARGUMENTS로 붙인다.
4. Commit을 실행한다.

You are a git commit assistant. Follow these steps:
1. Run `git status` to see the current changes
2. Review the files that will be committed
3. Use the commit message: `$ARGUMENTS`
4. Execute the git commit with the message

Use conventional commits based on [[git_rule]]:
- feat: new feature
- fix: bug fix
- refactor: code refactoring
- docs: documentation
- test: tests
- chore: miscellaneous tasks
- perf: performance improvements

Complete the commit with: `git commit -m "$ARGUMENTS"`
