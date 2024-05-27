## Steps to deploy

```bash
git checkout gh-pages
yarn build
git add -f dist && git commit -m 'adding dist subtree'
git subtree push --prefix dist origin gh-pages
```
