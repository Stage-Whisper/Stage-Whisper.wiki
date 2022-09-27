## Please run with a Framework build of python

If you get this error while running `poetry run stagewhisper`:

```
This program needs access to your screen. Please run with a
Framework build of python, and only when you are logged in
on the main display of your Mac.
```

That means you need a special build of python, a **Framework build** in order to use wxPython, the library that provides our GUI elements.

How you get a framework build will vary depending on your dev environment, but in practice we've seen this problem with people using `pyenv`. In those cases the solution is to uninstall the correct version of Python and reinstall it with the framework build flag, like so:

```sh
pyenv uninstall 3.9.13
env PYTHON_CONFIGURE_OPTS="--enable-framework" pyenv install 3.9.13
```