Welcome to the ReachabilityAnalysis.jl wiki!

---

## How to permanently delete all preview branches

```julia
git rm -rf "previews/PR*"
git commit -m "delete previews"
git branch gh-pages-new $(echo "delete history" | git commit-tree HEAD^{tree})
git push --force origin gh-pages-new:gh-pages
git checkout master
git branch -D gh-pages gh-pages-new
```

See [this comment](https://github.com/JuliaReach/ReachabilityAnalysis.jl/issues/428#issuecomment-793056771).