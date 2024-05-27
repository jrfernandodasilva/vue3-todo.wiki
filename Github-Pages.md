## Steps to deploy

```bash
git branch -D gh-pages
git push -d origin gh-pages
git checkout -b gh-pages
yarn build
git add -f dist && git commit -m 'adding dist subtree'
git subtree push --prefix dist origin gh-pages
git checkout main
```
