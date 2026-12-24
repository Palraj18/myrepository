# Comparing Git branches

Use this repository to practice reviewing a branch without pushing or merging it. The default branch is `master`.

## Inspect the examples

```sh
git clone https://github.com/Palraj18/myrepository.git
cd myrepository
git log --oneline --graph --decorate --all -12
git log --oneline -- branch.file1
```

The first command after cloning and changing directories shows recent branch history. The second narrows the history to [branch.file1](branch.file1). Try it with [b1file.txt](b1file.txt) to compare the two files.

## Preview a change

Run `git switch -c practice/compare`. Add a line to [prog1.txt](prog1.txt) in your editor and leave [prog2.txt](prog2.txt) unchanged.

```sh
git diff --stat
git add prog1.txt
git commit -m "Practice comparing branches"
git diff --name-only master...HEAD
git diff master...HEAD -- prog1.txt
```

The name-only comparison should list just `prog1.txt`. The three dots compare your branch with its common ancestor with `master`, similar to the changes shown in a pull request. Uncommitted edits are excluded.

## Return to the starting point

Run `git status --short` and check that the working tree is clean. Then run `git switch master`. Your practice commit remains on `practice/compare`. To revisit it, run `git switch practice/compare`.
