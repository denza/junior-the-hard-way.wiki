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

## Admin page

Now go to ```http://localhost:8000/admin/``` and log in with your information.

![admin login](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/55865130_2299459170106135_6448416219782447104_n.png?_nc_cat=103&_nc_ht=scontent-vie1-1.xx&oh=15005e4837aa9ce7b36bdaadadc52de0&oe=5D44C29A)

After that you should see this screen:

![Admin page](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/56214478_2314674765482664_3048111738483376128_n.png?_nc_cat=101&_nc_ht=scontent-vie1-1.xx&oh=f9d363f37fe1ac4e127f529a1a1a84f5&oe=5D4D5C44)

Here you can click on our models and view existing objects and create, update and delete existing ones.