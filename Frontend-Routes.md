# Flask Frontend Routes

These are the Flask routes used to serve the frontend of the application. In a React-Redux SPA, most of these routes would serve the same `index.html` file to let React Router take over routing on the client side.

If you're using Flask to serve the React app, these routes will deliver the SPA shell. Otherwise, they can render Jinja templates for SSR or fallback handling.

---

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

---

## Catch-All Route (Optional for SPA)

To make sure all unknown paths render the React app:

```python
@app.route('/<path:path>')
def catch_all(path):
    return render_template('index.html')
```

> **Note:** All these routes serve the same frontend SPA entry file (like `index.html`), assuming the React app handles routing client-side. If you're using Flask with Jinja templates for rendering pages server-side, each `render_template()` would point to a unique `.html` file instead.
