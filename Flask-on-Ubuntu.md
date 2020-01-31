# Quick start 

1. Create the project folder and get into the directory:
   ```
   mkdir microblog
   cd microblog
   ```

1. Creating virtual environment and activating it:
   ```
   python3 -m venv env
   source env/bin/activate
   ```

1. Install **Flask**:
   ```
   pip install flask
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

* ~/microblog/.flaskenv
   ```
   FLASK_APP=microblog.py
   FLASK_ENV=development
   ```

* ~/microblog/.microblog.py
   ```
   from app import app
   ```



