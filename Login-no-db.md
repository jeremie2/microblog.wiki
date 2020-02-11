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

## app/templates/routes.py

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

