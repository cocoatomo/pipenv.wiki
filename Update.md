# Precondition

```
$ git remote -v
origin	https://github.com/cocoatomo/pipenv.git (fetch)
origin	https://github.com/cocoatomo/pipenv.git (push)
upstream	https://github.com/kennethreitz/pipenv.git (fetch)
upstream	https://github.com/kennethreitz/pipenv.git (push)
```

```
$ cd docs
$ cat Makefile
# Minimal makefile for Sphinx documentation
#

# You can set these variables from the command line.
SPHINXOPTS    =
SPHINXBUILD   = sphinx-build
SPHINXPROJ    = pipenv
SOURCEDIR     = .
BUILDDIR      = _build

# Put it first so that "make" without argument is like "make help".
help:
	@$(SPHINXBUILD) -M help "$(SOURCEDIR)" "$(BUILDDIR)" $(SPHINXOPTS) $(O)

.PHONY: help Makefile

html-ja: clean
	@$(SPHINXBUILD) -M html "$(SOURCEDIR)" "$(BUILDDIR)" -D language=ja $(O)

gettext:
	@$(SPHINXBUILD) "$(SOURCEDIR)" locales/pot -b gettext -E -D gettext_compact=0 -d _build/.doctrees $(O)

# Catch-all target: route all unknown targets to Sphinx using the new
# "make mode" option.  $(O) is meant as a shortcut for $(SPHINXOPTS).
%: Makefile
	@$(SPHINXBUILD) -M $@ "$(SOURCEDIR)" "$(BUILDDIR)" $(SPHINXOPTS) $(O)
```

# How to generate .po files

```bash
## generate .pot files from .rst files
cd docs
make gettext

## generate .po files from .pot files
sphinx-intl update -p locales/pot -l ja
```

# How to update .pot files

```bash
## merge from original
git fetch --all
git checkout translate-ja
git merge origin/translate-ja
git merge --no-ff upstream/master

cd docs
make gettext
git add locales/pot
git commit -m 'Update .pot files'
git push origin translate-ja

cd locales
tx push -s
```