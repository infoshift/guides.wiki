## Ingridients


* [SQLAlchemy](http://www.sqlalchemy.org/)

## Steps

### 1) Identify the data you want to store.

Fields (or data properties) should be individually identified. The properties of a user for example are:

* `first_name`
* `last_name`
* `username`
* `created_at`

### 2) Define the schema of the object you want to persist.

`Schema`, according to the dictionary is 

> a representation of a plan or theory in the form of an outline or model.

In SQLAlchemy, these schemas are called models (from the concept [MVC](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)).

Having installed SQLAlchemy in your application, you can define a schema this way:

```python
db = SQLAlchemy()

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    first_name = db.Column(db.String(255))
    last_name = db.Column(db.String(255))
    username = db.Column(db.String(255), unique=True)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)  # from datetime import datetime
```

### 3) Actually persisting the data

Like every other classes, a model class can be instantiated. Passing arguments via keys (or kwargs) will automatically assign them to the instance's respective properties.

```python
user_instance = User(first_name="Jesse", last_name="Panganiban", username="jpanganiban")
```

You can then use the `db.session` object to actually persist the data.

```python
db.session.add(user_instance)
db.session.commit()
```

### 4) Your data is now persisted.

If you check the database, you should see the entry that we have in the database.