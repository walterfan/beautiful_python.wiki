Welcome to the beautiful_python wiki!

# Get Started
## prepare your environment

Recommend Python version 3 and [virtualenv](virtualenv), another option is [pipenv](pipenv)
Take [virtualenv](virtualenv) as example

```
brew install libev
brew install graphviz
brew install python3

pip install virtualenv
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt

```

# Learn and practice

## Beautiful Libraries
* [asyncio](asyncio), [aiohttp](aiohttp)
* [aiortc](aiortc)
* [python3-dtls](python3-dtls)

# FAQ
* [decorator](decorator)
* [lambda](lambda)

## how to upgrade python to 3.9 on ubuntu16
```
apt-get update
apt-key adv --refresh-keys --keyserver keyserver.ubuntu.com
apt-get -y install software-properties-common
add-apt-repository ppa:deadsnakes/ppa
apt-get update     
apt-get -y install python3.9 python3.9-distutils
apt remove python3.5-minimal -y
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py \
    && python3.9 get-pip.py \
    && rm get-pip.py
```
ln -sf /usr/bin/python3.9 /usr/bin/python3