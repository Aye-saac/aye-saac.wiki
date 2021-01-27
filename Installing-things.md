You can either work by installing all the dependencies yourself, or you can just use Docker and **all of these steps are unneeded**.

## Prerequisites

Because of operating systems, there are slightly different instructions for Windows. However, there are some general instructions that apply to all operating systems. 

*Note: If you wish to know, you can check out [the details for why certain things are needed](https://github.com/Aye-saac/aye-saac/wiki/Why-we-use-certain-things).*

1. Install [Git LFS](https://github.com/git-lfs/git-lfs/wiki/Installation).
1. Install [RabbitMQ](https://www.rabbitmq.com/download.html)
1. Install [pyenv](https://github.com/pyenv/pyenv)
1. Install [Poetry](https://python-poetry.org/docs/) 
1. Install [HDF5](https://www.hdfgroup.org/downloads/hdf5) (needed for TensorFlow)

## Dependencies 

1. Clone the repo and navigate to the folder
1. Get the right Python version with `pyenv install`
1. Install the dependencies with `poetry install` — Poetry automatically creates a virtualenv for the project, so you don't _need_ to do that separately.
    - Before installing any of the dependencies, you can run `poetry config virtualenvs.in-project true` to have Poetry store the `.venv/` within the same folder. This is optional though and isn't needed, so don't worry if for some reason it doesn't work. Don't worry, it's already in the `.gitignore`. 
1. Run any "download" scripts within [`scripts/`](https://github.com/Aye-saac/aye-saac/tree/main/scripts) to download models to local files.  
1. Done. 



