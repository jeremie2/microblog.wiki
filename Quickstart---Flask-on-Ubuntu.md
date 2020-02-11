# Index

1. [Project and virtual environment](#Project-and-virtual-environment)
1. [Basic files](#Basic-files)
1. [Running Flask](#Running-Flask)
1. [Stop Flask and virtual environment](#Stop-Flask-and-virtual-environment)

# Project and virtual environment 

1. Create the project folder and get into the directory:
   ```
   mkdir microblog
   cd microblog
   ```

1. Creating virtual environment and activating it:
   ```
   python3 -m venv venv
   source env/bin/activate
   ```

1. Install **Flask**:
   ```
   pip install flask python-dotenv
   ```
# Basic files

Structure of the project:
```
microblog/
| venv/
| templates/
|   | home.html
| app/
|   | __init__.py
|   | routes.py
| microblog.py
| .flaskenv

```

Create files and directories:
```
mkdir app ./app/templates
touch .flaskenv microblog.py ./app/__init__.py ./app/routes.py ./app/templates/home.html
```

### File's content

* microblog/**.flaskenv**
   ```
   FLASK_APP=microblog.py
   FLASK_ENV=development
   ```

* microblog/**microblog.py**
   ```python
   from app import app
   ```

* microblog/app/**\_\_init\_\_.py**
   ```python
   from flask import Flask

   app = Flask(__name__)

   from app import routes
   ```

* microblog/app/**routes.py**
   ```python
   from app import app
   from flask import render_template, url_for

   @app.route('/')
   @app.route('/index')
   @app.route('/home')
   def index():
      return render_template('home.html', title='Home')
   ```

* microblog/app/templates/**home.html**
   ```html
   <h1>{{ url_for('index') }}</h1>
   <p>Hello world!</p>
   ```

# Running Flask

1. Command:
   ```
   flask run
   ```
1. Here we are: [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

# Stop Flask and virtual environment

1. To stop the server press **[Ctrl + C]**
1. To exit from virtual environment ran the command:
   ```
   deactivate
   ```
