```
git remote add go https://go.googlesource.com/go
git fetch go
git branch go-tip go/master
git filter-branch -f --subdirectory-filter src/crypto/tls -- go-tip
git rebase -i # use commits from go-tip
```

```
git branch go-vendor go/master
git filter-branch -f --subdirectory-filter src/vendor/golang_org/x/crypto/ -- go-vendor
git merge -s ours --no-commit go-vendor
git read-tree --prefix=vendor/golang_org/x/crypto/ -u go-vendor
```