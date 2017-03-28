## Add conda-forge

```
conda config --add channels conda-forge
```

## Configure pocean-core

```
git clone https://github.com/pyoceans/pocean-core
cd pocean-core
conda create -n ott-pocean python=3.5
source activate ott-pocean
conda install --file requirements.txt
python setup.py develop
```

> The last step may fail pending resolution of [this issue](https://github.com/pyoceans/pocean-core/issues/19), a workaround is to edit `README.md` and remove the non-printing characters.

## Configure ott-utils

```
source activate ott-pocean
git clone https://github.com/joefutrelle/ott-utils
cd ott-utils
git checkout pocean
conda install --file requirements.txt
```

> It will not be necessary to checkout pocean once that branch is merged.