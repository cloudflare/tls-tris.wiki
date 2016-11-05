```
git remote add go https://go.googlesource.com/go
git fetch go
git branch go-tip go/master
git filter-branch -f --subdirectory-filter src/crypto/tls -- go-tip
git rebase -i # use commits from go-tip
```

```
git branch -f go-vendor go/master
git filter-branch -f --subdirectory-filter src/vendor/golang_org/x/crypto/ -- go-vendor
git filter-branch --tree-filter 'mkdir -p vendor/golang_org/x/crypto && git ls-tree --name-only $GIT_COMMIT | xargs -I files mv files vendor/golang_org/x/crypto'  -- go-vendor
```