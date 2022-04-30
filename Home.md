Welcome to the beautiful_python wiki!

1) prepare your environment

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

2) create your environment file

Take Flask as example

```
# vi .env

FLASK_APP=beautiful_python

MAIL_SERVER = smtp.163.com
MAIL_PORT = 465
MAIL_USE_SSL = true
MAIL_USE_TLS = false
MAIL_USERNAME = ***@163.com
MAIL_PASSWORD = ******

ADMIN_DEFAULT_EMAIL=yourname@163.com
ADMIN_DEFAULT_PASSWORD=*****
```