# Disclaimer

:bangbang: **If you have in mind to clone my repo and use it in production... just think twice! As a learning project I can't guarantee the correctness of the contents, there could be mistakes and it could be unsafe (not following best practice while building the project).**

I'm using this repo just to learn [Flask](https://www.palletsprojects.com/p/flask/) web framework, building a blog step by step following **The Flask Mega-Tutorial** by *Miguel Grinberg*.<br>
While studying a technology I like to document the topic I'm learning. This wiki will help me to fix the concepts :wink:  

# Quickstart Flask on Ubuntu

The [Quickstart Flask on Ubuntu](Quickstart---Flask-on-Ubuntu) shows how to start with a basic but working project.<br>

### Module vs Package

As reported in many tutorials there are two ways to deliver a Flask project:
* __module__: good for small projects (even a single file project)
* __package__: good for bigger project so that you can separate routing, templates, database, users... into separated files and folders.

The "package way" is the chosen one for this microblog project.

### Structure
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