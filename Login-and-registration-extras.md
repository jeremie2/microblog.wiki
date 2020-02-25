## Login required

The **@login_required** decorator can be used when you want users to visit a page only after login.<br>
Here an example inside **routes.py**:
```python
@app.route("/")
@app.route("/index")
@login_required
def index():
...
```