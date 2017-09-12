# How to generate/update .po files

```bash
## generate .pot files from .rst files
sphinx-build -E -b gettext -D gettext_compact=False -d _build/.doctrees . locales/pot

## generate .po files from .pot files
sphinx-intl update -p locales/pot -l ja

## By default, sphinx-intl uses a ./locale directory, but Sphinx uses a ./locales directory.
cp -rp locale/ja locales/
rm -rf locale
```

# How to build Japanese documents

```bash
make -e SPHINXOPTS="-D language=ja" html
```
