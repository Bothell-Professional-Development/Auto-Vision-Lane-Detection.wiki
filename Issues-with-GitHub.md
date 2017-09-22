# Wiki commits

I've had issues committing changes from local to repository. It was solved by https://github.com/git-lfs/git-lfs/issues/2291#issuecomment-305887405
```
    rm .git/hooks/pre-push
    git push
```
