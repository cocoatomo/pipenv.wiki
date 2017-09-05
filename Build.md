# How to generate .po files

```bash
make gettext
sphinx-intl update -p _build/gettext -l ja

## By default, sphinx-intl uses a ./locale directory, but Sphinx uses a ./locales directory.
mv locale/ja locales/ja
```

# How to build Japanese documents

```bash
make -e SPHINXOPTS="-D language=ja -D gettext_compact=False" html
```
