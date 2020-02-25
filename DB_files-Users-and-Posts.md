# Database files

Here a list of files related to the database.

# config.py

Old lines (already there) have been commented just to highlight new strings :wink: 

```python
#import os
basedir = os.path.abspath(os.path.dirname(__file__))

#class Config(object):
#    SECRET_KEY = os.environ.get('SECRET_KEY') or 'you-will-never-guess'
    
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or \
        'sqlite:///' + os.path.join(basedir, 'app.db')

    SQLALCHEMY_TRACK_MODIFICATIONS = False
```

* __basedir = os.path.abspath(os.path.dirname(__file__))__<br>
   **basedir** is actually the absolute path to the `microblog` folder:<br>
  * os.path.dirname(\_\_file\_\_) = `microblog`<br>
  * os.path.abspath(microblog) = `/home/USER_NAME/microblog`

* __SQLALCHEMY_DATABASE_URI__ = ...<br>
   As already seen with SECRET_KEY, we check now whether the **DATABASE_URL** environment variable has been set. If not, we create a custom database URI to be passed to **SQLALCHEMY_DATABASE_URI** variable.<br>
  * __os.path.join__ is going to join `basedir` and `'app.db'` separated by a slash **/**.<br>
  Being *basedir = /home/USER_NAME/microblog*, the result is `/home/USER_NAME/microblog/app.db`.<br>
   Finally the custom address will be: `sqlite:////home/USER_NAME/microblog/app.db`.

* **SQLALCHEMY_TRACK_MODIFICATIONS = False**<br>
   Set to **False** to avoid "annoying" messages.

# app/\_\_init\_\_.py

Add to `app/__init__.py` the following lines:
```python
#from flask import Flask
#from config import Config
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate

#app = Flask(__name__)
#app.config.from_object(Config)
db = SQLAlchemy(app)
migrate = Migrate(app, db)

#from app import routes
from app import models
```
As usual this file is used to create instances, in this of the database and the migration (which run modification to the database).<br>
Also the module **models** have been imported. Inside it there will be the database structure and rules.

# app/models.py

We use a classes to set database elements. This means no need to use classic SQL queries but attributes and methods instead.

```python
from datetime import datetime
from app import db

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(64), index=True, unique=True)
    email = db.Column(db.String(120), index=True, unique=True)
    password_hash = db.Column(db.String(128))
    posts = db.relationship('Post', backref='author', lazy='dynamic')

    def __repr__(self):
        return '<User {}>'.format(self.username)

class Post(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    body = db.Column(db.String(140))
    timestamp = db.Column(db.DateTime, index=True, default=datetime.utcnow)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'))

    def __repr__(self):
        return f'<Post {self.body}>'

@login.user_loader
def load_user(id):
    return User.query.get(int(id))
```

Please note:
* __posts__: this isn't a field, it's just use to mark the **relationship** between the two tables. It is very useful and versatile. For example while entering a new post:
   ```
   ## u = variable set for one of the users
   p = Post(body='my first post!', author=u)
   ```
   going straight to the user without passing from user_id of the Post table.
   Or in a loop:
   ```
   posts = Post.query.all()
   for i in posts:
      print(i.id, i.author.username, i.body)
   ```
   Look how it can be combined into the attribute **i.author.username**.
* __user_id__: is marked as **db.ForeignKey('user.id')**, where **user.id** is a reference to the id of Users table.  
* __user loader__: the load_user(id) function is simply getting the user by querying the db. The decorator comes here to load the user in memory during his navigation.  
   ```python
   @login.user_loader
   def load_user(id):
       return User.query.get(int(id))
   ```