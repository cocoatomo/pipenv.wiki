# How to build Japanese documents

```bash
cd docs/locales
tx pull -l ja
git add ja
git commit -m 'Update .po files'
git push origin translate-ja

cd ..
make -e SPHINXOPTS="-D language=ja" clean html
```
