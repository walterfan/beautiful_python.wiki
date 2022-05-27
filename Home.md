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

# Cookbook
* [decorator](decorator)
* [iterator](iterator)
* [generator](generator)
* [lambda](lambda)
* [pytest](pytest)

# FAQ
## How to make statistics for test coverage?

refer to https://coverage.readthedocs.io/en/6.1.2/index.html

```
coverage run -m pytest arg1 arg2 arg3
```
 
## which test framework is better? 
Check details of [unittest](unittest), [pytest](pytest), [asynctest](asynctest) or [doctest](doctest)

## Install python3.7 on Ubuntu16
```
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.7

# Create virtual environment with python3.7
sudo apt-get install python3-pip
sudo pip3 install virtualenv
virtualenv -p /usr/bin/python3.7 venv
source venv/bin/activate
```

