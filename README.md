# AirBnB_clone

**A command-line clone of the AirBnB backend: the first step of the ALX Software Engineering "HolbertonBnB" web application, built in Python with a command interpreter, JSON file storage and unit tests.**

## What it does

- A `BaseModel` class handles initialization, serialization and deserialization of every object.
- Instances flow through `Instance <-> dict <-> JSON string <-> file` via a `FileStorage` engine that persists to `file.json`.
- `console.py` is a `cmd`-based interpreter (prompt `(hbnb) `) for creating, showing, updating and destroying objects.
- `web_static/` holds the static HTML/CSS prototype of the AirBnB front end (no JavaScript, fake content).

## Project layout

| Path | Description |
|------|-------------|
| `console.py` | Command interpreter (`HBNBCommand`) |
| `models/base_model.py` | `BaseModel`: `id`, `created_at`, `updated_at`, `save()`, `to_dict()` |
| `models/user.py`, `state.py`, `city.py`, `place.py`, `amenity.py`, `review.py` | Classes inheriting from `BaseModel` |
| `models/engine/file_storage.py` | `FileStorage`: JSON serialization to `file.json` |
| `tests/` | `unittest` suites mirroring the `models/` layout |
| `web_static/` | Static HTML pages (`0-index.html` to `8-index.html`, `100-index.html` to `103-index.html`), CSS and images |

## Console commands

Supported classes: `BaseModel`, `User`, `State`, `City`, `Place`, `Amenity`, `Review`.

| Command | Description |
|---------|-------------|
| `create <class>` | Create an instance, save it and print its id |
| `show <class> <id>` | Print one instance |
| `destroy <class> <id>` | Delete an instance |
| `all [<class>]` | List all instances, optionally of one class |
| `update <class> <id> <attribute> "<value>"` | Set or update an attribute |
| `count <class>` | Count instances of a class |
| `help`, `quit`, `EOF` | Help and exit |

Dot syntax is also supported: `<class>.all()`, `<class>.count()`, `<class>.show(<id>)`, `<class>.destroy(<id>)`, `<class>.update(<id>, <attribute>, <value>)` and `<class>.update(<id>, <dictionary>)`.

## Run it locally

Requires Python 3 (the project targets Python 3.8 on Ubuntu 20.04).

```bash
# Interactive
./console.py
(hbnb) create User
(hbnb) all User
(hbnb) quit

# Non-interactive
echo "all" | ./console.py

# Tests
python3 -m unittest discover tests
```

## Authors

- Tewodros Atirsaw Awedew
- Idowu Iyanuoluwa
- Bereket Zelalem
