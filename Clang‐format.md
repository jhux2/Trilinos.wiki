This page contains some notes for working with clang-format.

# clang-format configuration
The clang format file for the MueLu package can be found at https://github.com/trilinos/Trilinos/blob/master/packages/muelu/.clang-format .

# clang-format github action

PRs that contain code changes to `packages/muelu/` are checked using the action at
https://github.com/trilinos/Trilinos/blob/master/.github/workflows/muelu_clang_format.yml

In order for other packages to be checked, add them under `source`.

# git pre-commit hooks
https://pre-commit.com allows to run clang-format locally.
Create a file `.pre-commit-config.yaml` in the root of the Trilinos source tree:
```yaml
files: "packages/muelu/.*pp"
repos:
-   repo: https://github.com/pre-commit/mirrors-clang-format
    rev: v14.0.1
    hooks:
    - id: clang-format
      types_or: [c++, c, cuda]
```
Then install pre-commit via
```shell
python3 -m pip install pre-commit
pre-commit install

```

# Ignoring large commits
The first run of clang-format can make a lot of changes. In order to not spoil `git-blame` we maintain a list of these commits in `.git-blame-ignore-revs`. In order to configure git to ignore them, simply do:
```shell
git config blame.ignoreRevsFile .git-blame-ignore-revs
```