# How to generate .po files

```bash
sphinx-build -E -b gettext -D gettext_compact=False -d _build/.doctrees . locales/pot
sphinx-intl update -p locales/pot -l ja

## By default, sphinx-intl uses a ./locale directory, but Sphinx uses a ./locales directory.
mv locale/ja locales/
```

# How to build Japanese documents

```bash
make -e SPHINXOPTS="-D language=ja" html
```
