

### ブランチ

・`main` - リリースブランチ。直接コミット禁止

・`development` - `feature`ブランチをマージするブランチ。リリース前に回帰テストを行う。

・`hotfix` - 緊急度の高い修正を加える際に使うブランチ

・`feature/${機能名}` - 新規機能開発ブランチ

## コミットメッセージ 

- feat: (new feature for the user, not a new feature for build script)
- fix: (bug fix for the user, not a fix to a build script)
- docs: (changes to the documentation)
- style: (formatting, missing semi colons, etc; no production code change)
- refactor: (refactoring production code, eg. renaming a variable)
- test: (adding missing tests, refactoring tests; no production code change)
- chore: (updating grunt tasks etc; no production code change)


## 運用

① `feature`ブランチは`development`から切る

② `development`へのマージは`create a merge commit`

③ `main`へのマージは`squash merge`

④ 緊急度の高いバグは`hotfix`ブランチを`main`から切って、直接mainへ`squash merge`

