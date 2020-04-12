This is the recommended way to get setup but you are more than welcome to use any other way you choose. Support for other methods will be limited. 

## Prerequisites

Because of operating systems, there are slightly different instructions for Windows. However, there are some general instructions that apply to all operating systems. 

*Note: If you wish to know, you can check out [the details for why certain things are needed](https://github.com/Aye-saac/aye-saac/wiki/Why-we-use-certain-things).*

1. Install [Git LFS](https://github.com/git-lfs/git-lfs/wiki/Installation).
1. Install [RabbitMQ](https://www.rabbitmq.com/download.html)
1. Install Portaudio if you're not on Windows so Pyaudio will install: ( https://people.csail.mit.edu/hubert/pyaudio/#downloads )
1. Ensure your GitHub account has access to the [secret Alana utils repository](https://github.com/Hangsii/secret_alana_utils). _Note: if you cannot see the repository, you do not have access._ 

_Note: If you issues with installing the utils package, maybe try using ssh?_

## Dependencies 

### If you have `bash` (MacOS/Linux/["Windows Subsystem for Linux"](https://docs.microsoft.com/en-us/windows/wsl/install-win10))

1. Install [pyenv](https://github.com/pyenv/pyenv) or similar
1. Install [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv) WITH the optional steps
1. Install recommended python version: `pyenv install 3.7.5`
1. Set the installed version of python to the global version: `pyenv global 3.7.5`
1. Install [Poetry](https://python-poetry.org/docs/) 
1. Clone the repo and navigate to the folder
1. (Hopefully temporary!) Inside this folder, clone the [Alana utils repository](https://github.com/Hangsii/secret_alana_utils)
1. Create a virtual environment to prevent packages populating your base: `pyenv virutalenv 3.7.5 ayesaac-3.7.5`
1. Set the local python version in the repo folder: `pyenv local ayesaac-3.7.5`
1. Install the dependencies with `poetry install`
1. Done. 

Assuming you followed the ["optional" instructions for pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv#activate-virtualenv), whenever you navigate to the repository in your terminal, it _should_ automatically activate the environment, meaning you shouldn't need to run `pyenv activate` (or something similar).

#### Installing poetry on Linux systems



### If you don't have `bash` (Windows)

If you don't have bash, consider installing the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10). If you _really_ don't want to install that **[to be added]**.

## Setup with an IDE

As _pyenv-virtualenv_ is like virtualenv, IDEs like PyCharm should work nicely with your environment. I used [this answer from StackOverflow](https://stackoverflow.com/a/51545578) to get my PyCharm working properly. 