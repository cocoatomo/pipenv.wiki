# How to build Japanese documents

```bash
cd docs/locales
tx pull -l ja

cd ..
make -e SPHINXOPTS="-D language=ja" clean html
```
