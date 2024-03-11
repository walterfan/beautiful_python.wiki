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

## 什么是闭包?

函数 inner 定义在函数 f 的作用域中，并且在 inner 中使用了 f 中的局部变量 n，这就构成了一个闭包。闭包绑定了外部的变量，所以调用函数 f 的结果是打印 1 和『x』。这类似于普通模块函数和模块中定义的全局变量的关系，修改外部变量能影响内部作用域中的值，而在内部作用域中定义同名变量则将遮蔽（隐藏）外部变量。

```
def calculate():
    num = 1
    def inner_func():
        nonlocal num
        num += 2
        return num
    return inner_func

# call the outer function
odd = calculate()

# call the inner function
print(odd())
```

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

