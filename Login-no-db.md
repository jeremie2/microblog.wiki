# Login form with no db

**The following instruction are just useful to build a graphical login form, no database has been yet set up**.

## Pip

**flask-ftw** will make things easier to build an html form following the best practices. 

```
pip install flask-wtf
```

## config.py

First time we meet **conf.py**. Going on adding new features to the app, we'll need to add some more configurations into this file.
There are different ways to implement rules, the tutorial I'm following suggest to use a class... I'll see later on the advantage for doing that.

* **os.environ** return a dictionary with all the environment variables set on our system.
* **os.environ.get('SECRET_KEY')** get the value of SECRET_KEY if available.

```python
import os

class Config(object):
    SECRET_KEY = os.environ.get('SECRET_KEY') or "fallback_key..."
```

## app/\_\_init\_\_.py

In this case we load configuration "_from_object_". Remember that there are other ways to do that depending on the configuration system we use.

```python
from config import Config 

app.config.from_object(Config)
```

## app/forms.py

This is the base for the *login.html* page.
Setting *username*, *password*, etc.. we are going to tell to the template how the form will look and act.

```python
from flask_wtf import FlaskForm
from wtforms import StringField, PasswordField, BooleanField, SubmitField
from wtforms.validators import DataRequired

class LoginForm(FlaskForm):
    username = StringField('Username', validators=[DataRequired()])
    password = PasswordField('Password', validators=[DataRequired()])
    remember_me = BooleanField('Remember Me')
    submit = SubmitField('Sign In')
```

## app/routes.py

We import the class **LoginForm**, we create an instance of it (**form = LoginForm()**) and passing into *render_template* **form=form** the *login.html* page will be able to build the login form.

```python
from flask import render_template, url_for, redirect, flash
from app.forms import LoginForm

@app.route("/login", methods=['GET', 'POST'])
def login():
    form = LoginForm()
    if form.validate_on_submit():
        flash(f"You are logged in as usere: { form.username.data }, remember me: {form.remember_me.data}")
        return redirect(url_for('index'))
    return render_template('login.html', title="Sign In", form=form)
```

If **login works**:
   1. _flash_ function generate a message for the user that will be displayed into the *index* page;
   1. the user is redirect to _index_.

If login **doesn't works**, user will still see _login_ page with highlighted errors.

## app/templates/login.html

Thanks to flask-wtk package and the LoginForm class, we don't have to write almost any html string to build the form. We just use variables like *form.username* into Jinja templates.

```html
{% extends "base.html" %}
{% block content %}
<h1>Login</h1>
<form action='' method='post' novalidate>
{{ form.hidden_tag() }}
    <p>
        {{ form.username.label }}<br>
        {{ form.username(size=32) }}<br>
        {% for error in form.username.errors %}
        <span style="color: red;">[{{ error }}]</span>
        {% endfor %}
    </p>
    <p>
        {{ form.password.label }}<br>
        {{ form.password(size=32) }}<br>
        {% for error in form.password.errors %}
        <span style="color: red;">[{{ error }}]</span>
        {% endfor %}
    </p>
    <p>
        {{ form.remember_me() }}
        {{ form.remember_me.label }}
    </p>
    <p>
        {{ form.submit() }}
    </p>
</form>
{% endblock %}
```
In case of login errors red messages will be displayed.

## app/templates/base.html

_base.html_ has been enriched with a "with block". If login works properly user will see the message built inside _routes.py_ with the _flash_ function.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    {% if title %}
    <title>{{ title }} - Microblog</title>
    {% else %}
    <title>Welcome to Microblog</title>
    {% endif %}
    <meta name="viewport" content="width=device-width, initial-scale=1">
</head>
<body>
    <p>
        Microblog:
        <a href="{{ url_for('index') }}">Home</a>
        <a href="{{ url_for('login') }}">Login</a>
        <hr>
    </p>
    {% with messages = get_flashed_messages() %}
    {% if messages %}
    <ul>
        {% for message in messages %}
        <li>{{ message }}</li>
        {% endfor %}
    </ul>
    {% endif %}
    {% endwith %}
    {% block content %}{% endblock %}
</body>
</html>
```