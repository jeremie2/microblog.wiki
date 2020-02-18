# Password Hashing

A quick view to the **werkzeug.security** module and its functions:
* **generate_password_hash**
* **check_password_hash**

Run *flask shell*:
```
>>> from werkzeug.security import generate_password_hash, check_password_hash
>>> hash = generate_password_hash('pippolo')
>>> hash
'pbkdf2:sha256:150000$iq1GEJdC$ab6d6980faa0ef41937b4e9ef0a8431bb01aa3d1ed0cef9a0f2b6a1a992fdca3'

>>> check_password_hash(hash, 'trespolo')
False
>>> check_password_hash(hash, 'pippolo')
True
```

# app/models.py

The previous functions can be implemented into  **set_password** and **check_password** methods:

```python
from werkzeug.security import generate_password_hash, check_password_hash
# from datetime import datetime
# from app import db

# class User(db.Model):
#     id = db.Column(db.Integer, primary_key=True)
#     username = db.Column(db.String(64), index=True, unique=True)
#     email = db.Column(db.String(120), index=True, unique=True)
#     password_hash = db.Column(db.String(128))
#     posts = db.relationship('Post', backref='author', lazy='dynamic')

#     def __repr__(self):
#         return '<User {}>'.format(self.username)

    def set_password(self, password):
        self.password_hash = generate_password_hash(password)

    def check_password(self, password):
        return check_password_hash(self.password_hash, password)

# class Post(db.Model):
#     id = db.Column(db.Integer, primary_key=True)
#     body = db.Column(db.String(140))
#     timestamp = db.Column(db.DateTime, index=True, default=datetime.utcnow)
#     user_id = db.Column(db.Integer, db.ForeignKey('user.id'))

#     def __repr__(self):
#         return f'<Post {self.body}>'
```
Here a quick exemple how they work:
```
>>> u = User(username='sara', email='sara@mail.com')
>>> u.set_password('pippolo')
>>> u.check_password('trespolo')
False
>>> u.check_password('pippolo')
True
```

