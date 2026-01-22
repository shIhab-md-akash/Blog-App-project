# Django Blog Application

A simple and elegant blog application built with Django, featuring user authentication, post creation, editing, and deletion capabilities.

## Features

- ✅ User Registration & Authentication
- ✅ Create, Read, Update, Delete (CRUD) Blog Posts
- ✅ User Authorization (only authors can edit/delete their posts)
- ✅ Responsive Design with Bootstrap
- ✅ Secure Logout Functionality
- ✅ Post Timestamps (created and updated dates)
- ✅ SQLite Database

## Tech Stack

- **Backend**: Django 6.0.1
- **Database**: SQLite3
- **Frontend**: HTML, CSS, Bootstrap 5.3.2
- **Authentication**: Django Built-in Auth System

## Project Structure

```
blogproject/
├── blog/                          # Main app
│   ├── migrations/                # Database migrations
│   ├── templates/blog/            # Blog app templates
│   │   ├── base.html             # Base template
│   │   ├── home.html             # Home page
│   │   ├── post_detail.html      # Single post view
│   │   ├── create_post.html      # Create post form
│   │   ├── edit_post.html        # Edit post form
│   │   ├── register.html         # User registration
│   │   └── login.html            # User login
│   ├── models.py                 # Data models
│   ├── views.py                  # Views logic
│   ├── urls.py                   # URL routing
│   ├── forms.py                  # Forms
│   └── admin.py                  # Django admin config
├── blogproject/                   # Project settings
│   ├── settings.py               # Django settings
│   ├── urls.py                   # Main URL config
│   └── wsgi.py                   # WSGI config
├── templates/                     # Project-wide templates
│   ├── base.html                 # Main base template
│   └── registration/             # Auth templates
│       ├── login.html
│       ├── logout.html
│       └── signup.html
├── manage.py                      # Django management
├── db.sqlite3                     # SQLite database
└── .gitignore                     # Git ignore rules
```

## Installation & Setup

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Step 1: Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/django-blog-app.git
cd django-blog-app
```

### Step 2: Create Virtual Environment
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install django==6.0.1
```

### Step 4: Apply Migrations
```bash
python manage.py migrate
```

### Step 5: Create Superuser (Admin Account)
```bash
python manage.py createsuperuser
```
Follow the prompts to create an admin user.

### Step 6: Run Development Server
```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`

## Usage

### User Registration
1. Navigate to `/register` or click "Register" link
2. Enter username and password
3. Submit the form to create an account
4. You'll be automatically logged in

### Create a Blog Post
1. After login, click "New Post"
2. Enter title and content
3. Click "Create Post"
4. You'll be redirected to home page with your new post

### View Posts
1. Homepage displays all blog posts
2. Click on any post to view full details
3. See author name and creation date

### Edit Your Post
1. Go to any of your posts
2. Click "Edit" button
3. Modify title and content
4. Click "Update" to save changes

### Delete Your Post
1. Go to your post
2. Click "Delete" button
3. Post will be removed

### Logout
1. Click "Logout" in navigation menu
2. You'll be logged out and redirected to login page

## Database Models

### Post Model
```python
- title: CharField (max 200 characters)
- content: TextField
- author: ForeignKey (User)
- created_date: DateTimeField (auto-set on creation)
- updated_date: DateTimeField (auto-update on save)
```

## URL Routes

| URL | Purpose |
|-----|---------|
| `/` | Home page - List all posts |
| `/post/<id>/` | View single post |
| `/create/` | Create new post |
| `/edit/<id>/` | Edit existing post |
| `/delete/<id>/` | Delete post |
| `/register/` | User registration |
| `/signup/` | Alternative signup page |
| `/login/` | User login |
| `/logout/` | User logout |
| `/admin/` | Django admin panel |

## Authentication

- **Login Required**: Creating, editing, and deleting posts require authentication
- **Authorization**: Only post authors can edit or delete their own posts
- **Logout**: Secure POST-based logout with CSRF protection

## Admin Panel

Access Django admin at `/admin/` with your superuser credentials to:
- Manage users
- Manage blog posts
- View timestamps and author information

## Security Features

- ✅ CSRF Protection on all forms
- ✅ Password hashing for user accounts
- ✅ POST-based logout (prevents CSRF attacks)
- ✅ User authentication decorators
- ✅ Authorization checks for post ownership

## Configuration

Key settings in `blogproject/settings.py`:
- `DEBUG = True` (development only, set to False for production)
- `SECRET_KEY` - Django secret key
- `ALLOWED_HOSTS` - Allowed domain names
- `INSTALLED_APPS` - Registered applications
- `DATABASES` - SQLite configuration

## Common Commands

```bash
# Create migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver

# Open Django shell
python manage.py shell

# Collect static files (production)
python manage.py collectstatic
```

## Troubleshooting

### Posts not updating
- Ensure you're logged in as the post author
- Clear browser cache if changes don't appear
- Check browser console for errors

### Logout not working
- Ensure JavaScript is enabled
- Check that CSRF token is in the form
- Verify logout link is a POST form, not a GET link

### Database errors
- Run `python manage.py migrate` to apply pending migrations
- Delete `db.sqlite3` and run migrations fresh if needed

## Future Enhancements

- [ ] Comments system
- [ ] Categories/Tags for posts
- [ ] Search functionality
- [ ] Pagination for posts
- [ ] User profiles
- [ ] Like/Vote system
- [ ] Email notifications
- [ ] Social media sharing

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Author

Created as a simple Django learning project.

## Support

For issues or questions, please open an issue on GitHub.

---

**Happy Blogging!** 📝
