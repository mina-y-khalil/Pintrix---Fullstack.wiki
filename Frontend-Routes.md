# Flask Frontend Routes



## Homepage / Feed

```python
@app.route('/')
def index():
    return render_template('index.html')  # Or serve React entrypoint
```

---

## Login Page

```python
@app.route('/login')
def login():
    return render_template('index.html')  # React handles /login route
```

---

## Signup Page

```python
@app.route('/signup')
def signup():
    return render_template('index.html')
```

---

## Single Pin View

```python
@app.route('/pins/<int:pin_id>')
def show_pin(pin_id):
    return render_template('index.html')
```

---

## Create Pin Page

```python
@app.route('/create-pin')
def create_pin():
    return render_template('index.html')
```

---

## Edit Pin Page

```python
@app.route('/pins/<int:pin_id>/edit')
def edit_pin(pin_id):
    return render_template('index.html')
```

---

## All Boards Page

```python
@app.route('/boards')
def all_boards():
    return render_template('index.html')
```

---

## Single Board View

```python
@app.route('/boards/<int:board_id>')
def show_board(board_id):
    return render_template('index.html')
```

---

## Create Board Page

```python
@app.route('/create-board')
def create_board():
    return render_template('index.html')
```

---

## Favorites Page

```python
@app.route('/favorites')
def favorites():
    return render_template('index.html')
```

---

## User Profile Page

```python
@app.route('/profile/<int:user_id>')
def user_profile(user_id):
    return render_template('index.html')
```



