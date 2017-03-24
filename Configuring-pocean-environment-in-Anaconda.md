## Configure pocean-core

```
git clone https://github.com/pyoceans/pocean-core
cd pocean-core
conda create -n ott-pocean python=3.5
source activate ott-pocean
conda install --file requirements.txt
python setup.py develop
```

> Note: the last step may fail pending resolution of [this issue](https://github.com/pyoceans/pocean-core/issues/19), a workaround is to edit `README.md` and remove the non-printing characters.

## Configure ott-utils

With the `ott-pocean` environment activated:

```
git clone https://github.com/joefutrelle/ott-utils
cd ott-utils
git checkout pocean
conda install --file requirements.txt
```