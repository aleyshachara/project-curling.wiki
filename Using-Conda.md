https://conda.io/miniconda.html

By default, `conda` will be usable from CMD on Windows and Terminal on Unix-like OSs. There are tutorials on how to set it up using powershell on the internet if you prefer that.

1. If you don't have an environment setup, run `conda create --name env_name package_name`. Note that you must at specify at least one package name.

2. To start using an environment, run `source activate snowflakes`(Unix) `activate snowflakes`(Win). After this, calling `python` will use the activated environments

3. When installing packages, use `conda install package_name`. This will install the compiled python package instead of the interpreted one. If conda can't find your package, use `pip install`.

And that's it! This allows you to create multiple environments in python with different packages.
