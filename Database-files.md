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