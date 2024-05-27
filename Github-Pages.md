## Steps to deploy

```bash
git checkout -b gh-pages
yarn build
git add -f dist && git commit -m 'adding dist subtree'
git subtree push --prefix dist origin gh-pages
git checkout main
git branch -D gh-pages
```
