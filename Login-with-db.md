In this part we learn how to manage user's registration and session.

## pip

```
pip install flask-login
```

## app/\_\_init\_\_.py

As usual we import the object and then we create an instance:

```python
# from flask import Flask
# from config import Config
# from flask_sqlalchemy import SQLAlchemy
# from flask_migrate import Migrate
from flask_login import LoginManager

# app = Flask(__name__)
# app.config.from_object(Config)
# db = SQLAlchemy(app)
# migrate = Migrate(app, db)
login = LoginManager(app)

# from app import routes, models
```

## app/models.py

The UserMixin class provides useful properties as:
* **is_authenticated**
* **is_active**
* **is_anonymous**
* **get_id()**

which make easy to manage the sessions of the users. We'll see them in action into **app/routes.py**.

```python
# from werkzeug.security import generate_password_hash, check_password_hash
# from datetime import datetime
# from app import db
from flask_login import UserMixin
from app import login

class User(UserMixin, db.Model):
#     id = db.Column(db.Integer, primary_key=True)
#     username = db.Column(db.String(64), index=True, unique=True)
#     email = db.Column(db.String(120), index=True, unique=True)
#     password_hash = db.Column(db.String(128))
#     posts = db.relationship('Post', backref='author', lazy='dynamic')

#     def __repr__(self):
#         return '<User {}>'.format(self.username)

#     def set_password(self, password):
#         self.password_hash = generate_password_hash(password)

#     def check_password(self, password):
#         return check_password_hash(self.password_hash, password)

# class Post(db.Model):
#     id = db.Column(db.Integer, primary_key=True)
#     body = db.Column(db.String(140))
#     timestamp = db.Column(db.DateTime, index=True, default=datetime.utcnow)
#     user_id = db.Column(db.Integer, db.ForeignKey('user.id'))

#     def __repr__(self):
#         return f'<Post {self.body}>'

@login.user_loader
def load_user(id):
    return User.query.get(int(id))
```
At the end of the file there's a *user loader* function which help flask to track the user.
Every time the logged in user visits a page, flask_login will get the ID and load the user.

## app/routes.py

```python
# from app import app
# from flask import render_template, url_for, redirect, flash
# from app.forms import LoginForm
from flask_login import current_user, login_user
from app.models import User

# @app.route("/")
# @app.route("/index")
# def index():
#     return render_template('index.html', title='Home')

# @app.route("/login", methods=['GET', 'POST'])
# def login():
    if current_user.is_authenticated:
        return redirect(url_for('index'))
#     form = LoginForm()
#     if form.validate_on_submit():
        user = User.query.filter_by(username=form.username.data).first()
        if user is None or not user.check_password(form.password.data):
            flash('Invalid username or password')
            return redirect(url_for('login'))
        login_user(user, remember=form.remember_me.data)
#         return redirect(url_for('index'))
#     return render_template('login.html', title="Sign In", form=form)
```

With the UserMixin used into `models.py`, is now available the **is_authenticated** property. If *True*, then user is redirected to the index other wise again to login (last line of the code).

If user is logging in and `form.validate_on_submit()` return True, the given __username__ will be filtered:
* if it isn't stored into db or `user.check_password()` return False, then an error message will be displayed and user will be redirect again to login;
* else `login_user()` registers the user as logged and set *current_user* to user. User will be redirect to index.

## app/templates/base.html

The header can be modified so that it will dynamically show login or logout link:
```html
<body>
    <p>
        Microblog:
        <a href="{{ url_for('index') }}">Home</a>
        {% if current_user.is_anonymous %}
        <a href="{{ url_for('login') }}">Login</a>
        {% else %}
        <a href="{{ url_for('logout') }}">Logout</a>
        <hr>
    </p>
...
```