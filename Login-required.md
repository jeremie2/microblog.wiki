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

In the first part after a couple of new imports, you can see the **@login_required** decorator.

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
Inside the **login()** function will be place the code that will redirect the user to the page that he wanted to visit before login:


```python
@app.route('/login', methods=['GET', 'POST'])
def login():
    if current_user.is_authenticated:
        return redirect(url_for('index'))
    form = LoginForm()
    if form.validate_on_submit():
        user = User.query.filter_by(username=form.username.data).first()
        if user is None or not user.check_password(form.password.data):
            flash('Invalid username or password')
            return redirect(url_for('login'))
        login_user(user, remember=form.remember_me.data)
        ## END OF EXISTING CODE

        next_page = request.args.get('next')
        if not next_page or url_parse(next_page).netloc != '':
            next_page = url_for('index')
        return redirect(next_page)

        ## BEGIN OF EXISTING CODE
        ## commented old redirect 
        #return redirect(url_for('index'))
    return render_template('login.html', title="Sign In", form=form)
```

If the user has been sent to `login.html` into the URL it will be set the **next** variable:
```
 /login?next=/index
```
* __next__ = /index

Let's see the code:
```python
next_page = request.args.get('next')
if not next_page or url_parse(next_page).netloc != '':
    next_page = url_for('index')
return redirect(next_page)
```
* __request__: contains all the GET informations.
* __request.args__: stores the informations into a dictionary.
* __request.args.get('next')__: returns the page passed to the **next** variable.. which is **/index**.

Then an example:
* url = `https://www.hello.com/login?next=/index`
* __url_parse(url)__ = URL(scheme='https', netloc='www.hello.com', path='/login', query='next=/index', fragment='')<br>**url_parse** turns a web address into a tuple made of url components.
* __url_parse(url).netloc__ method return the **netloc** component, in our example `www.hello.com`.

That said there are 3 cases:
1. Someone arrived directly to login, **next** and therefore **next_page** have **not** been set:<br>
   **→ redirect to index**.
1. **next_page** is a relative url (no netloc component):<br>
   **→ redirect to relative url**.
1. **next** is set to an absolute url. :bangbang:It could be an attacker that wants to steal user's credential redirecting him to an external site after login.<br>
   **→ redirect to index**.