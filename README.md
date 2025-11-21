# SecureShare - Django File Sharing Application

A full-featured Django web application for secure file sharing and collaboration, converted from the original HTML/JS prototype.

## 🌟 Features

### File Management
- 📤 **Upload Files**: Multi-file upload with drag-and-drop
- 📁 **Organize in Folders**: Custom folder creation and management
- 🔍 **Search & Filter**: Find files quickly
- 📊 **File Operations**: Download, rename, move, delete
- 📝 **File Properties**: View detailed file information

### User Management
- 👤 **User Profiles**: Customizable user profiles
- 🔐 **Authentication**: Secure login/logout
- 👥 **User Roles**: Admin and regular users
- 📈 **Storage Quotas**: Per-user storage limits

### Sharing & Collaboration
- 🔗 **File Sharing**: Share files with other users
- 📧 **Email Notifications**: Get notified of activities
- 📅 **Activity Log**: Track all file operations
- 🔒 **Access Control**: Manage file permissions

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/JohnHinsonIII/SecureShare-Django.git
cd SecureShare-Django
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Run migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

5. **Create superuser**
```bash
python manage.py createsuperuser
```

6. **Run development server**
```bash
python manage.py runserver
```

7. **Access the application**
- Main app: http://127.0.0.1:8000/
- Admin panel: http://127.0.0.1:8000/admin/

## 📁 Project Structure

```
SecureShare-Django/
├── manage.py              # Django management script
├── requirements.txt       # Python dependencies
├── README.md             # This file
├── .gitignore            # Git ignore rules
├── secureshare/          # Main project directory
│   ├── __init__.py
│   ├── settings.py       # Project settings
│   ├── urls.py          # URL routing
│   └── wsgi.py          # WSGI config
└── files/                # Files app
    ├── __init__.py
    ├── models.py         # Data models
    ├── views.py          # View functions
    ├── urls.py           # App URLs
    ├── forms.py          # Django forms
    ├── admin.py          # Admin configuration
    ├── templates/        # HTML templates
    │   └── files/
    │       ├── base.html
    │       ├── dashboard.html
    │       ├── upload.html
    │       └── file_list.html
    └── static/           # Static files (CSS, JS)
        ├── css/
        └── js/
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
```

### Database Setup

By default, uses SQLite. To use PostgreSQL:

1. Install psycopg2: `pip install psycopg2-binary`
2. Update `.env`:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/secureshare
```

## 📊 Models

### File Model
```python
- name: CharField
- size: BigIntegerField
- file_type: CharField
- file: FileField
- folder: ForeignKey(Folder)
- owner: ForeignKey(User)
- created: DateTimeField
- modified: DateTimeField
- shared: BooleanField
```

### Folder Model
```python
- name: CharField
- owner: ForeignKey(User)
- created: DateTimeField
```

### UserProfile Model
```python
- user: OneToOneField(User)
- storage_quota: BigIntegerField
- storage_used: BigIntegerField
- department: CharField
- phone: CharField
```

## 🛠️ Management Commands

```bash
# Create migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Collect static files
python manage.py collectstatic

# Run tests
python manage.py test

# Start development server
python manage.py runserver

# Start shell
python manage.py shell
```

## 🎨 Customization

### Change Theme Colors

Edit `files/static/css/style.css`:
```css
:root {
    --primary-color: #0066cc;
    --secondary-color: #4a90e2;
    --success-color: #28a745;
}
```

### Add Custom Folder Types

Edit `files/models.py` and add to FOLDER_CHOICES.

### Modify Storage Quotas

Update in admin panel or `files/models.py`.

## 🔐 Security

### Production Checklist

- [ ] Set `DEBUG = False` in settings
- [ ] Use strong `SECRET_KEY`
- [ ] Configure `ALLOWED_HOSTS`
- [ ] Use HTTPS
- [ ] Set up proper database (PostgreSQL)
- [ ] Enable CSRF protection
- [ ] Configure email backend
- [ ] Set up file upload limits
- [ ] Enable user authentication
- [ ] Configure secure cookies
- [ ] Set up backup strategy

### Security Features

- ✅ CSRF protection enabled
- ✅ XSS protection
- ✅ SQL injection protection (ORM)
- ✅ Secure password hashing
- ✅ User authentication required
- ✅ File access control
- ✅ Input validation

## 📱 API Endpoints

```
GET  /                    # Dashboard
GET  /files/              # File list
POST /files/upload/       # Upload file
GET  /files/<id>/         # File detail
PUT  /files/<id>/rename/  # Rename file
DEL  /files/<id>/delete/  # Delete file
POST /folders/create/     # Create folder
GET  /profile/            # User profile
POST /share/<id>/         # Share file
```

## 🧪 Testing

Run tests:
```bash
python manage.py test
```

Run specific test:
```bash
python manage.py test files.tests.FileTestCase
```

## 🚀 Deployment

### Deploy to Heroku

```bash
# Install Heroku CLI
heroku create secureshare-app

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Set environment variables
heroku config:set SECRET_KEY=your-secret-key
heroku config:set DEBUG=False

# Deploy
git push heroku main

# Run migrations
heroku run python manage.py migrate

# Create superuser
heroku run python manage.py createsuperuser
```

### Deploy to Digital Ocean

1. Create a droplet
2. Install Python, pip, PostgreSQL
3. Clone repository
4. Set up virtual environment
5. Configure nginx and gunicorn
6. Set up SSL with Let's Encrypt

## 📖 Documentation

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [Deployment Guide](./docs/DEPLOYMENT.md)
- [API Documentation](./docs/API.md)

## 🐛 Troubleshooting

### Common Issues

**Issue**: Migration errors
```bash
python manage.py migrate --run-syncdb
```

**Issue**: Static files not loading
```bash
python manage.py collectstatic --clear
```

**Issue**: Permission denied on file upload
```bash
chmod -R 755 media/
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write tests
5. Submit a pull request

## 📄 License

MIT License - Free to use for personal and commercial projects.

## 🙏 Credits

- Original HTML/JS prototype by SecureShare
- Converted to Django by [Your Name]
- Built with Django 4.2

## 📧 Support

For issues and questions:
- GitHub Issues: [Create an issue](https://github.com/JohnHinsonIII/SecureShare-Django/issues)
- Email: support@secureshare.com

---

**Built with ❤️ using Django**

*Last Updated: November 21, 2025*
