# Install/uninstall virtual environments created with pipenv

Assumes that Jupyter-Lab is installed on your system (outside a virtual env).

* enter virtual env with `pipenv shell`
* `pipenv install ipykernel`
* python -m ipykernel install --user --name=[YOUR_NAME_FOR_THIS_ENV]

Now you should be able to start `jupyter-lab` on your system (outside the virtual env) and it will offer you to start a notebook using this virtualenv

Source:[[https://janakiev.com/blog/jupyter-virtual-envs/]]