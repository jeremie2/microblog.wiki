It can append that we want a user to visit a page only after the login. Here an example with a **hidden homepage** before login.

## app/\_\_init\_\_.py
```python
...
from flask_login import LoginManager
...

...
login = LoginManager(app)
login.login_view = 'login'
...
```

## app/routes.py

```python
...
from flask import request
from werkzeug.urls import url_parse
...

@app.route("/")
@app.route("/index")
@login_required
def index():
...
```