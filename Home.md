Welcome to the beautiful_python wiki!

# Get Started
## setup pip mirror

```
mkdir -p ~/.pip
cat <<EOF > ~/.pip/pip.conf
[global]
trusted-host =  mirrors.aliyun.com
index-url = http://mirrors.aliyun.com/pypi/simple
EOF
```

## setup virtual environment
```
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```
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

## use jupyter notebook

```
nohup ./bin/jupyter notebook --ip <host> --port 8888 &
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
* [struct](struct)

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
wget https://www.python.org/ftp/python/3.7.9/Python-3.7.9.tgz
tar xvfz Python-3.7.9.tgz
cd Python-3.7.9
./configure
make
make install


```

