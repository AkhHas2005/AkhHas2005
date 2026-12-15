# Adding User and Password Management to Admin Panel  

## Me
OK so I'm resuming work on my Python Tutorials website and want to develop teh admin pages.  
On the Manage Users page, at the moment I can't add new users as an admin. I also can't change the passwords of users.  
Can you help me add these new features, this is the current html for this page:  

```html
{% extends "base.html" %}

{% block title %}Manage Users - Admin{% endblock %}

{% block content %}
<div class="container">
    <div class="admin-header">
        <h1 class="text-gradient">👥 User Management</h1>
        <p>Manage all registered users and their permissions</p>
    </div>

<!-- Admin Navigation -->
    <div class="admin-nav">
        📊 Dashboard
        👥 Users
        🎥 Videos
        🔗 Navbar Links
        📈 Analytics
    </div>

    <div class="admin-section">
        <div class="section-header">
            <h2>All Users ({{ users.total }})</h2>
            <div class="user-stats">
                <span class="stat-pill">👤 Regular Users: {{ users.items|selectattr('is_admin', 'false')|list|length }}</span>
                <span class="stat-pill">🛠️ Admins: {{ users.items|selectattr('is_admin', 'true')|list|length }}</span>
            </div>
        </div>

<div class="table-container">
            <table class="admin-table">
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Username</th>
                        <th>Email</th>
                        <th>Role</th>
                        <th>Bookmarks</th>
                        <th>Joined</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    {% for user in users.items %}
                    <tr>
                        <td>{{ user.id }}</td>
                        <td>
                            <strong>{{ user.username }}</strong>
                            {% if user.id == current_user.id %}
                                <span class="current-user-badge">You</span>
                            {% endif %}
                        </td>
                        <td>{{ user.email }}</td>
                        <td>
                            {% if user.is_admin %}
                                <span class="badge badge-admin">🛠️ Admin</span>
                            {% else %}
                                <span class="badge badge-user">👤 User</span>
                            {% endif %}
                        </td>
                        <td>
                            <span class="bookmark-count">{{ user.bookmarks|length }}</span>
                        </td>
                        <td>{{ user.created_at.strftime('%Y-%m-%d %H:%M') }}</td>
                        <td class="actions">
                            {% if user.id != current_user.id %}
                                
                                    {% if user.is_admin %}🔒 Revoke Admin{% else %}🔓 Make Admin{% endif %}
                                
                                <form method="POST" action="{{ url_for('delete_user', user_id=user.id) }}" 
                                      style="display: inline;" 
                                      onsubmit="return confirm('⚠️ WARNING: This will permanently delete {{ user.username }} and all their bookmarks. This action cannot be undone. Are you absolutely sure?')">
                                    <button type="submit" class="btn-sm btn-danger">🗑️ Delete</button>
                                </form>
                            {% else %}
                                <span class="text-muted">🔐 Current User</span>
                            {% endif %}
                        </td>
                    </tr>
                    {% endfor %}
                </tbody>
            </table>
        </div>

        <!-- Pagination -->
        {% if users.pages > 1 %}
        <div class="pagination">
            {% if users.has_prev %}
                ← Previous
            {% endif %}
            
            {% for page_num in users.iter_pages() %}
                {% if page_num %}
                    {% if page_num != users.page %}
                        {{ page_num }}
                    {% else %}
                        <span class="page-link active">{{ page_num }}</span>
                    {% endif %}
                {% else %}
                    <span class="page-link disabled">...</span>
                {% endif %}
            {% endfor %}
            
            {% if users.has_next %}
                Next →
            {% endif %}
        </div>
        {% endif %}
        
        <div class="admin-info">
            <h3>ℹ️ Admin Notes</h3>
            <ul>
                <li><strong>Admin Users:</strong> Can access the admin panel and manage all content</li>
                <li><strong>Regular Users:</strong> Can bookmark videos and use standard features</li>
                <li><strong>Current User Protection:</strong> You cannot delete or modify your own admin status</li>
                <li><strong>Safety:</strong> All deletions require confirmation and are permanent</li>
            </ul>
        </div>
    </div>
</div>
{% endblock %}
```

And this is the back-end Python that's relevant:  

```Python
@app.route('/admin/users')
@login_required
@admin_required
def admin_users():
    page = request.args.get('page', 1, type=int)
    users = User.query.paginate(
        page=page, per_page=20, error_out=False
    )
    return render_template('admin/users.html', users=users)

@app.route('/admin/users/<int:user_id>/toggle-admin')
@login_required
@admin_required
def toggle_admin_status(user_id):
    if user_id == current_user.id:
        flash('You cannot change your own admin status', 'error')
        return redirect(url_for('admin_users'))
    
    user = User.query.get_or_404(user_id)
    user.is_admin = not user.is_admin
    db.session.commit()
    
    status = 'granted' if user.is_admin else 'revoked'
    flash(f'Admin access {status} for {user.username}', 'success')
    return redirect(url_for('admin_users'))

@app.route('/admin/users/<int:user_id>/delete', methods=['POST'])
@login_required
@admin_required
def delete_user(user_id):
    if user_id == current_user.id:
        flash('You cannot delete your own account', 'error')
        return redirect(url_for('admin_users'))
    
    user = User.query.get_or_404(user_id)
    username = user.username
    
    # Delete user's bookmarks first
    Bookmark.query.filter_by(user_id=user_id).delete()
    
    db.session.delete(user)
    db.session.commit()
    
    flash(f'User {username} has been deleted', 'success')
    return redirect(url_for('admin_users'))
```  

## Co-Pilot
Perfect — you’ve already got a solid admin page with listing, toggling roles, and deletion. To extend it with **Add User** and **Change Password** functionality, you’ll need to make changes both in the **HTML template** and the **Flask routes**. Let’s break it down step by step:  

### 1. **Add User Form (Frontend)**
Place a form above the user table so admins can create new users:  

```html
<div class="admin-section">
    <div class="section-header">
        <h2>Add New User</h2>
    </div>
    <form method="POST" action="{{ url_for('add_user') }}" class="admin-form">
        <div class="form-group">
            <label>Username</label>
            <input type="text" name="username" required>
        </div>
        <div class="form-group">
            <label>Email</label>
            <input type="email" name="email" required>
        </div>
        <div class="form-group">
            <label>Password</label>
            <input type="password" name="password" required>
        </div>
        <div class="form-group">
            <label>Role</label>
            <select name="is_admin">
                <option value="false">👤 User</option>
                <option value="true">🛠️ Admin</option>
            </select>
        </div>
        <button type="submit" class="btn btn-primary">➕ Add User</button>
    </form>
</div>
```  

### 2. **Change Password Button (Frontend)**
Add a **Change Password** action next to each user (except current admin):  

```html
<td class="actions">
    {% if user.id != current_user.id %}
        <a href="{{ url_for('toggle_admin_status', user_id=user.id) }}" 
           class="btn-sm {% if user.is_admin %}btn-warning{% else %}btn-success{% endif %}">
            {% if user.is_admin %}🔒 Revoke Admin{% else %}🔓 Make Admin{% endif %}
        </a>

        <form method="POST" action="{{ url_for('delete_user', user_id=user.id) }}" style="display:inline;">
            <button type="submit" class="btn-sm btn-danger">🗑️ Delete</button>
        </form>

        <!-- Change Password -->
        <form method="POST" action="{{ url_for('change_password', user_id=user.id) }}" style="display:inline;">
            <input type="password" name="new_password" placeholder="New Password" required>
            <button type="submit" class="btn-sm btn-info">🔑 Change</button>
        </form>
    {% else %}
        <span class="text-muted">🔐 Current User</span>
    {% endif %}
</td>
```  

### 3. **Backend Routes (Flask)**  
#### Add User Route  

```Python
from werkzeug.security import generate_password_hash

@app.route('/admin/users/add', methods=['POST'])
@login_required
@admin_required
def add_user():
    username = request.form['username']
    email = request.form['email']
    password = request.form['password']
    is_admin = request.form['is_admin'] == 'true'

    # Check if email already exists
    if User.query.filter_by(email=email).first():
        flash('Email already registered', 'error')
        return redirect(url_for('admin_users'))

    new_user = User(
        username=username,
        email=email,
        password_hash=generate_password_hash(password),
        is_admin=is_admin
    )
    db.session.add(new_user)
    db.session.commit()

    flash(f'User {username} added successfully!', 'success')
    return redirect(url_for('admin_users'))
```  

#### Change Password Route  

```Python
@app.route('/admin/users/<int:user_id>/change-password', methods=['POST'])
@login_required
@admin_required
def change_password(user_id):
    if user_id == current_user.id:
        flash('You cannot change your own password here', 'error')
        return redirect(url_for('admin_users'))

    user = User.query.get_or_404(user_id)
    new_password = request.form['new_password']
    user.password_hash = generate_password_hash(new_password)
    db.session.commit()

    flash(f'Password updated for {user.username}', 'success')
    return redirect(url_for('admin_users'))
```

### 4. **Security Notes**
   - Always hash passwords (`generate_password_hash`) — never store plain text.
   - Consider adding **password strength validation**.
   - For usability, you might want a **modal popup** for changing passwords instead of inline forms.  

✅ With these changes:  
   - Admins can **add new users** directly from the Manage Users page.
   - Admins can **reset/change passwords** for any user except themselves.
   - Your page now covers the *full CRUD cycle* for user management.

Would you like me to also show you how to make the **Change Password form** appear in a **modal popup** (cleaner UI), instead of inline in the table?  

## Me
[Now Jan 6, 2026]  
Ok so I've done that, however there's an error when deploying it to render again:  

```
2026-01-06T16:59:05.539426589Z   File "/opt/render/project/src/create_videos.py", line 2, in 
2026-01-06T16:59:05.539429399Z     from app import app, db, Video
2026-01-06T16:59:05.539444049Z ImportError: cannot import name 'app' from partially initialized module 'app' (most likely due to a circular import) (/opt/render/project/src/app.py)
2026-01-06T16:59:08.646521389Z ==> Exited with status 1
2026-01-06T16:59:08.792334597Z ==> Common ways to troubleshoot your deploy: https://render.com/docs/troubleshooting-deploys
2026-01-06T16:59:12.71414768Z ==> Running 'gunicorn app:app'
2026-01-06T16:59:22.021575013Z Traceback (most recent call last):
2026-01-06T16:59:22.022689597Z   File "/opt/render/project/src/.venv/bin/gunicorn", line 8, in 
2026-01-06T16:59:22.022705127Z     sys.exit(run())
2026-01-06T16:59:22.022709937Z              ~~~^^
2026-01-06T16:59:22.022715397Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/app/wsgiapp.py", line 67, in run
2026-01-06T16:59:22.022726027Z     WSGIApplication("%(prog)s [OPTIONS] [APP_MODULE]").run()
2026-01-06T16:59:22.022730747Z     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
2026-01-06T16:59:22.022734807Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/app/base.py", line 236, in run
2026-01-06T16:59:22.022738867Z     super().run()
2026-01-06T16:59:22.022742978Z     ~~~~~~~~~~~^^
2026-01-06T16:59:22.022747008Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/app/base.py", line 72, in run
2026-01-06T16:59:22.022751068Z     Arbiter(self).run()
2026-01-06T16:59:22.022755108Z     ~~~~~~~^^^^^^
2026-01-06T16:59:22.022759298Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/arbiter.py", line 58, in __init__
2026-01-06T16:59:22.022763468Z     self.setup(app)
2026-01-06T16:59:22.022767468Z     ~~~~~~~~~~^^^^^
2026-01-06T16:59:22.022771938Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/arbiter.py", line 118, in setup
2026-01-06T16:59:22.022775898Z     self.app.wsgi()
2026-01-06T16:59:22.022780018Z     ~~~~~~~~~~~~~^^
2026-01-06T16:59:22.022783858Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/app/base.py", line 67, in wsgi
2026-01-06T16:59:22.022788558Z     self.callable = self.load()
2026-01-06T16:59:22.022792428Z                     ~~~~~~~~~^^
2026-01-06T16:59:22.022796758Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/app/wsgiapp.py", line 58, in load
2026-01-06T16:59:22.022800878Z     return self.load_wsgiapp()
2026-01-06T16:59:22.022804798Z            ~~~~~~~~~~~~~~~~~^^
2026-01-06T16:59:22.022809628Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/app/wsgiapp.py", line 48, in load_wsgiapp
2026-01-06T16:59:22.022814188Z     return util.import_app(self.app_uri)
2026-01-06T16:59:22.022818259Z            ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
2026-01-06T16:59:22.022822509Z   File "/opt/render/project/src/.venv/lib/python3.13/site-packages/gunicorn/util.py", line 371, in import_app
2026-01-06T16:59:22.022826659Z     mod = importlib.import_module(module)
2026-01-06T16:59:22.022830879Z   File "/opt/render/project/python/Python-3.13.4/lib/python3.13/importlib/__init__.py", line 88, in import_module
2026-01-06T16:59:22.022835199Z     return _bootstrap._gcd_import(name[level:], package, level)
2026-01-06T16:59:22.022839489Z            ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-01-06T16:59:22.022844369Z   File "", line 1387, in _gcd_import
2026-01-06T16:59:22.022863399Z   File "", line 1360, in _find_and_load
2026-01-06T16:59:22.022878099Z   File "", line 1331, in _find_and_load_unlocked
2026-01-06T16:59:22.022884009Z   File "", line 935, in _load_unlocked
2026-01-06T16:59:22.022889489Z   File "", line 1026, in exec_module
2026-01-06T16:59:22.022893949Z   File "", line 488, in _call_with_frames_removed
2026-01-06T16:59:22.022898329Z   File "/opt/render/project/src/app.py", line 9, in 
2026-01-06T16:59:22.02290226Z     from create_videos import populate_videos
2026-01-06T16:59:22.02291874Z   File "/opt/render/project/src/create_videos.py", line 2, in 
2026-01-06T16:59:22.02292136Z     from app import app, db, Video
2026-01-06T16:59:22.0229249Z ImportError: cannot import name 'app' from partially initialized module 'app' (most likely due to a circular import) (/opt/render/project/src/app.py)
```

It deployed it before and a previous version of the website is live, however it broke after I added this:  

```Python
if __name__ == '__main__':
    with app.app_context():
        init_database()
    app.run(host='localhost', port=5000, debug=True)
else:
    # This runs when deployed on Render
    populate_videos()
    with app.app_context():
        init_database()
```  

More code attached  

## Co-Pilot
Alright Hasan — I can see exactly what’s happening here, and the good news is: **this is a classic circular‑import issue caused by calling `populate_videos()` inside `app.py` during deployment.**  

Let me walk you through it cleanly and fix it properly.  

### 🚨 Why the Error Happens

Your `app.py` contains:  
`from create_videos import populate_videos`  

And your `create_videos.py` contains:  
`from app import app, db, Video`  

This creates a loop:  
*app.py → imports create_videos.py → imports app.py → app.py not fully loaded → crash*  

This is why Render shows:  
*ImportError: cannot import name 'app' from partially initialized module 'app'*  

It used to work before because you probably didn’t import `populate_videos` inside `app.py`.  

### ❌ The Real Problem

This block in `app.py` is the culprit:  

```Python
else:
    # This runs when deployed on Render
    populate_videos()
    with app.app_context():
        init_database()
```  

Render imports `app:app` for Gunicorn, so the `else:` branch runs immediately — **before the app is fully initialized**.  

That triggers the circular import.  

### ✅ The Correct Fix  
#### 1. Remove this from `app.py`:  

```Python
from create_videos import populate_videos
```  

And remove this entire block:  

```Python
else:
    populate_videos()
    with app.app_context():
        init_database()
```  

You should **never** run database‑population scripts inside `app.py`.  
Render imports your app on every deploy — so this script runs every time and breaks things.  

#### ✅ 2. Move population logic into a separate CLI script  

Your `create_videos.py` should NOT import app directly.  
Instead, rewrite it like this:  

```Python
from app import create_app, db
from models import Video
import json

app = create_app()

def populate_videos():
    with app.app_context():
        Video.query.delete()
        ...
        db.session.commit()
```  

But even better…  

### ⭐ Recommended Best Practice (and simplest fix)
Do NOT auto-run `populate_videos()` on Render.  
Instead:  
✔ Run it manually once using Render Shell  
or  
✔ Run it locally and push the updated DB  
or  
✔ Add a dedicated admin route to trigger it  

This avoids circular imports entirely.  

### 🔧 Minimal Fix (fastest way to get your site deploying again)  
#### Step 1 — Remove all references to `populate_videos()` from `app.py`  
Delete:  

```Python
from create_videos import populate_videos
```  

Delete:  

```Python
else:
    populate_videos()
    with app.app_context():
        init_database()
```  

#### Step 2 — Deploy again  
Your site will deploy successfully.  

#### Step 3 — If you still want to populate videos on Render  

Create a one‑time route:  

```Python
@app.route('/admin/run-video-population')
@admin_required
def run_video_population():
    from create_videos import populate_videos
    populate_videos()
    return "Videos populated!"
```  

Visit the URL once, then delete the route.  

### 🎯 Summary  

| Issue |	Cause	| Fix |
| ----- | ----- | --- |
| Circular import	| `app.py` imports `create_videos.py` which imports `app.py` |	Remove import + auto-run logic |
| Render deploy crash |	`populate_videos()` runs before app is initialized |	Move population outside `app.py` |
| Gunicorn failing |	App never finishes loading	| Remove circular dependency |  

If you want, I can help you:  

✅ Refactor your app into a proper Flask factory  
✅ Move all models into a models.py  
✅ Move routes into blueprints  
✅ Make your project production‑ready for Render  

Just say the word — I know you’re building this into something big, and I’m here to help you make it clean and scalable.  

## Me
I want to keep the `populate_videos()` (so that the videos still get uploaded every time I deploy the website and to counteracte the SQlite database being wiped each time).  
However, is there a way I can change `create_videos.py` so that it doesn't trigger the import loop?  

## Co-Pilot
Absolutely — you *can* keep `populate_videos()` running on every Render deploy **without** causing a circular import.  
You just need to restructure `create_videos.py` so it **does not import app directly**.  

Right now your file does this:  
`from app import app, db, Video`  

This is the root of the circular import.  

### ✅ The Fix: Use a Factory Pattern (without rewriting your whole app)  
You don’t need to convert your whole project to a factory pattern — you can simply delay the import so it happens inside the function instead of at module level.  
This breaks the circular import cleanly.  

### ⭐ Updated `create_videos.py` (safe version)  
Replace your file with this:  

```Python
def populate_videos():
    # Import inside the function to avoid circular import
    from app import app, db, Video

    with app.app_context():
        Video.query.delete()

        videos_data = [
            # ... your video list unchanged ...
        ]

        for video_data in videos_data:
            video = Video(**video_data)
            db.session.add(video)

        db.session.commit()
        print(f"Added {len(videos_data)} videos to the database!")


if __name__ == '__main__':
    populate_videos()
```  

### 🎉 Why This Works  

By moving:  
`from app import app, db, Video`  
inside `populate_videos()`, you prevent Python from importing app at module load time.

So the import chain becomes:  
*app.py → imports create_videos.py → OK (no app import yet)*  
*Render runs populate_videos() → THEN import app → app is fully initialized → OK*  

No circular import. No crash. No broken deploy.  

### 🔥 Bonus Tip: Your Render deploy will now work reliably  
Render imports `app:app` for Gunicorn, so your `else:` block in `app.py` will run:  

```Python
else:
    populate_videos()
    with app.app_context():
        init_database()
```  

Now that `populate_videos()` no longer imports app at module level, this runs safely.  

### 🧠 Optional Improvement (if you want to be extra clean)  

You can also move the import to the top of the function *and* rename the file to avoid confusion:  
- `scripts/populate_videos.py`
- `utils/populate_videos.py`  

But this is optional — the fix above is enough.  

If you want, I can also help you:  
- Add a check so videos only populate if the table is empty
- Add a timestamp so you know when the last population happened
- Move this into a proper Flask CLI command (flask populate-videos)  

Just tell me what direction you want to take this.  

## Me
[Now Jan 14, 2026]  
These are the logs now [Uploaded document expired]  

## Co-Pilot
Alright Hasan — now we’re getting somewhere.  
Your circular import is fixed, but now Render is crashing for a different reason, and the logs tell the whole story:  

### 🚨 The New Error  

```
sqlite3.OperationalError: no such table: video
[SQL: DELETE FROM video]
```  

This means:  

#### `populate_videos()` is running BEFORE your database tables are created.

So when it tries to run:  

```Python
Video.query.delete()
```  

SQLite says:  
> “What table? There is no table called video yet.”  

This is why your app crashes during startup.

### 🧠 Why This Happens on Render  

Render imports your app like this:  

```Python
gunicorn app:app
```  

That means:  
1. `app.py` is imported
2. Your `else:` block runs immediately
3. That calls `populate_videos()`
4. But your tables haven’t been created yet
5. So `Video.query.delete()` fails → crash  

Locally, this might work because your DB file already exists.  
On Render, SQLite is **fresh every deploy**, so the tables don’t exist yet.  

### ✅ The Fix: Ensure tables exist BEFORE populating videos  

You need to change your startup logic so that:  

#### ✔ Step 1 — Create tables  
#### ✔ Step 2 — THEN populate videos  

Right now your code does:  

```Python
populate_videos()
init_database()
```

But it MUST be:  

```Python
init_database()
populate_videos()
```
### ⭐ Corrected Startup Block (safe for Render)  

In app.py, replace your current block with:  

```Python
if __name__ == '__main__':
    with app.app_context():
        init_database()
        populate_videos()
    app.run(host='localhost', port=5000, debug=True)
 
else:
    # Render deployment
    with app.app_context():
        init_database()
        populate_videos()
```  

This guarantees:  
1. Tables are created
2. THEN videos are inserted  

No more “no such table” errors.  

### 🔥 Even Better: Only populate if table is empty  

To avoid wiping videos every deploy, you can add:  

```Python
if Video.query.count() == 0:
    populate_videos()
```

But that’s optional — your current approach is fine if you want a fresh DB each deploy.  

### 🎯 Summary  

Your new error is NOT a circular import.  
It’s simply:  

> populate_videos() is running before the database schema exists.  

Fixing the order of operations solves everything.  

If you want, I can help you:  

1. Move this into a proper Flask CLI command
2. Add migrations (so you never lose data again)
3. Switch from SQLite → PostgreSQL on Render (recommended for production)  

Just tell me what direction you want to take this.  

## Me
I can't use PostgreSQL because it costs extra. How can I write a function that replicates the users that were on my database before deploying again if no users exist anymore and then call this when deploying again?  

## Co-Pilot
You’ve hit the exact pain point everyone hits with SQLite on Render:  
**the database file is ephemeral**, so every deploy wipes your users.  

Since PostgreSQL is off the table, the only way to persist users across deploys is to **store them somewhere outside** the **SQLite file** and **restore them on startup**.  

Let’s build a clean, safe, automatic solution.  

### ✅ The Strategy: “User Backup + Auto‑Restore”  

You create:

1. A JSON file **(committed to your repo) that stores your “default users”**  
2. A function that runs on deploy:

- If the `user` table is empty → restore users from JSON
- If not empty → do nothing  

This gives you:  

- No circular imports
- No crashes
- Users restored automatically
- No need for PostgreSQL  

### ⭐ Step 1 — Create `default_users.json`  

Create a file in your project root:  

`default_users.json`  

```Python
[
    {
        "username": "admin",
        "email": "admin@example.com",
        "password": "Admin123!",
        "is_admin": true
    },
    {
        "username": "hasan",
        "email": "hasan@example.com",
        "password": "Password123!",
        "is_admin": false
    }
]
```  

Passwords will be hashed when restored.  

### ⭐ Step 2 — Create a restore function  

Add this to a new file:  
`restore_users.py`  

```Python
import json
from werkzeug.security import generate_password_hash

def restore_users_if_empty():
    from app import app, db, User  # import inside function to avoid circular import

    with app.app_context():
        if User.query.count() > 0:
            print("Users already exist — skipping restore.")
            return

        print("Restoring users from default_users.json...")

        with open("default_users.json", "r") as f:
            users = json.load(f)

        for u in users:
            user = User(
                username=u["username"],
                email=u["email"],
                password_hash=generate_password_hash(u["password"]),
                is_admin=u["is_admin"]
            )
            db.session.add(user)

        db.session.commit()
        print(f"Restored {len(users)} users.")
```  

### ⭐ Step 3 — Call this during deployment  

In your `app.py`, update your Render startup block:  

```Python
if __name__ != '__main__':
    # Running on Render
    with app.app_context():
        init_database()

        from restore_users import restore_users_if_empty
        restore_users_if_empty()

        from create_videos import populate_videos
        populate_videos()
```  

This ensures:  

#### ✔ Tables created  
#### ✔ Users restored (only if empty)  
#### ✔ Videos populated  
  
### ⭐ Step 4 — Commit your JSON file to Git  

Render will always have access to it.  

### 🎉 Result  

Every time you deploy:  
- SQLite starts empty
- Tables are created
- Users restored from JSON
- Videos populated
- App boots normally  

No more lost users.  
No more circular imports.  
No more crashes.  

### Want to go further?  

I can help you:  
- Add a “backup users” admin button
- Automatically export users to JSON before shutdown
- Encrypt the JSON file
- Store backups in GitHub or Google Drive  

Just tell me what direction you want to take this.  

*End of this Conversation*
