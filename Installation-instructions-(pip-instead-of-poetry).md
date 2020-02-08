## Prerequisites

*Note: If you wish to know, you can check out [the details for why certain things are needed](https://github.com/Aye-saac/aye-saac/wiki/Why-we-use-certain-things).*

1. Install [Git LFS](https://github.com/git-lfs/git-lfs/wiki/Installation).
1. Install Python 3.7
1. Upgrade pip >= 20.0.2 using `pip3 install —-upgrade pip`
1. Install [RabbitMQ](https://www.rabbitmq.com/download.html)

## Installation

Once the dependencies have been taken care of, you need to install different packages.

### `pip` installation

Run the following commands after installing RabbitMQ:

#### [TensorFlow](https://www.tensorflow.org/)

`TensorFlow for CPU only`
```
pip3 install --upgrade tensorflow==2.1.0
```
`TensorFlow for GPU`
```
pip3 install --upgrade tensorflow-gpu==2.1.0
```

#### Opencv

```
pip3 install --upgrade opencv-python
```

#### Pika

```
pip3 install --upgrade pika
```
