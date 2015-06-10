# Flask in Production: Gevent Server

[Guide from the official documentation](http://www.gevent.org/servers.html)

Running `app.run` on servers is slow. It uses only a single thread and doesn't do any multiplexing. To improve performance, we're going to use gevent.

## Installing Gevent

Installation is easy.

```bash
$ pip install gevent
```

## Setting-up Gevent

```python
# server.py

# Patch low-level libraries
from gevent import monkey
monkey.patch_all()

from gevent.wsgi import WSGIServer

# Import app
from server import app

#app.run()
WSGIServer((
    "0.0.0.0", # str(HOST)
    80,  # int(PORT)
), app.wsgi_app).serve_forever()

```

## Things to watch out for

Gevent patches low-level python standard libraries like `threading` and `socket`. Any library that uses `C extensions` might not work (ie. process hangs indefinitely)

## Known Issues

### MySQL

The `mysql-python` does not play well with `gevent`. You can use `pymysql` instead.

You can then change your `database_url` to declare your adapter:

```bash
DATABASE_URL=mysql+pymysql://<user>:<password>@<host>/<database> server.py
```

or install pymysql as mysql-python:

```python
# At the top of the server.py

import pymysql
pymysql.install_as_MySQLdb()
```