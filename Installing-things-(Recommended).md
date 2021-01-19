This is the recommended way to get setup but you are more than welcome to use any other way you choose. Support for other methods will be limited. 

## Prerequisites

Because of operating systems, there are slightly different instructions for Windows. However, there are some general instructions that apply to all operating systems. 

*Note: If you wish to know, you can check out [the details for why certain things are needed](https://github.com/Aye-saac/aye-saac/wiki/Why-we-use-certain-things).*

1. Install [Git LFS](https://github.com/git-lfs/git-lfs/wiki/Installation).
1. Install [RabbitMQ](https://www.rabbitmq.com/download.html)
1. Install [pyenv](https://github.com/pyenv/pyenv) with the Python version mentioned in `.python-version`
1. Install [Poetry](https://python-poetry.org/docs/) 
1. Install Portaudio if you're not on Windows so Pyaudio will install: ( https://people.csail.mit.edu/hubert/pyaudio/#downloads )
1. Install [HDF5](https://www.hdfgroup.org/downloads/hdf5) however you choose.

## Dependencies 

1. Clone the repo and navigate to the folder
1. Set the local python version in the repo folder: `pyenv local 3.8.6`
1. Install the dependencies with `poetry install` — Poetry automatically creates a virtualenv for the project, so you don't _need_ to do that separately.
1. Done. 


### If you are having issues with Mac OS 11+

Update `pip`, `setuptools` and `wheel` within the Poetry-created virtualenv manually, then try again.







### If you don't have `bash` (Windows)

If you don't have bash, consider installing the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10). If you _really_ don't want to install that **[to be added]**.

## Setup with an IDE

As _pyenv-virtualenv_ is like virtualenv, IDEs like PyCharm should work nicely with your environment. I used [this answer from StackOverflow](https://stackoverflow.com/a/51545578) to get my PyCharm working properly. 