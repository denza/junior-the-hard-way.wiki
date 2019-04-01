# Intro

Django has built in admin privileges. We are going to use it to monitor our models.

## Super user

Before we use the admin page, first we need to create a super user. 

```
py manage.py createsuperuser
Username (leave blank to use 'amar'): admin
Email address: admin@admin.com
Password:
Password (again):
Superuser created successfully.
```

## `admin.py`

After that we have to register our models, so that they are displayed on the admin page.

```
from django.contrib import admin
from .models import Blog, Post

admin.site.register(Blog)
admin.site.register(Post)
```

