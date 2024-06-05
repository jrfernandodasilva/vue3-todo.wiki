## Steps to deploy

```bash
git checkout main
git fetch && git pull
git branch -D gh-pages
git push -d origin gh-pages
git checkout -b gh-pages
yarn github-pages
git add -f dist && git commit -m 'feat(app): adding dist subtree'
git subtree push --prefix dist origin gh-pages
git checkout main
```
