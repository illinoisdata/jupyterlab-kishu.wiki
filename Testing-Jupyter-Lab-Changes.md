## Testing Changes

You can test changes locally or through the browser. 

Please view [Setting up a local development environment](https://jupyterlab.readthedocs.io/en/latest/developer/contributing.html#id5) for detailed information.

If you have issues with the local environment, you can use [Binder](https://mybinder.org/). There is more information about Binder [here](https://jupyterlab.readthedocs.io/en/latest/developer/contributing.html#id4). 

### Local development steps:

Clone the repository and set to current directory:
```
git clone git@github.com:illinoisdata/jupyterlab-kishu.git
cd jupyterlab-kishu
```

Set up python virtual environment:
```
python3 -m venv env
source env/bin/activate
```

Run the following commands to set up development environment:
```
pip install -e ".[dev,test]"
jlpm install
jlpm run build
jlpm run build:core
```

Build and launch jupyter lab:
```
jupyter lab build
jupyter lab --dev-mode --watch
```




