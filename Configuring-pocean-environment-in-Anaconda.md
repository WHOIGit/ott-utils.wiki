## Configure pocean-core

```
git clone https://github.com/pyoceans/pocean-core
cd pocean-core
conda create -n ott-pocean python=3.5
source activate ott-pocean
conda install --file requirements.txt
python setup.py develop
```

## Configure ott-utils

```
git clone https://github.com/joefutrelle/ott-utils
cd ott-utils
git checkout pocean
conda install --file requirements.txt
```