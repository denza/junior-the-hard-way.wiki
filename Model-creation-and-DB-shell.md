# Models for a simple Blog application

To implement models first we need to set up our database and learn about migrations.

This is covered in tutorials 6-10:

https://www.youtube.com/playlist?list=PL6gx4Cwl9DGBlmzzFcLgDhKTTfNLfX1IK


## App creation 

First let's create a blog app in our project file with the following code:
```
py manage.py startapp blog
```
After that we have to let our Django project know that we added an app. In setting.py : 
```
INSTALLED_APPS = [
    'blog.apps.BlogConfig', # <----- Add this

    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```
## Models file

For our application we are going to create two models at the moment:
* Blog model
* Post model

Every blog in our application will have many posts that belong to him, so we are going to make an one to many relationship between the blog model and the post model. Also it is good to define the `__str__(self)` method, so that we get the data printed when we do a query in the shell.

To define or models we should write something like this in the models.py file of our app:

```
from django.db import models
from django.conf import settings

class Blog(models.Model):
    blog_title = models.CharField(max_length = 50)
    
    def __str__(self):
        return self.blog_title

class Post(models.Model):
    blog = models.ForeignKey(Blog, on_delete = models.CASCADE)
    post_title = models.CharField(max_length = 50)
    post_text = models.TextField()

    def __str__(self):
        return self.post_title
```
In the later stages of this project we are going to add more data to each model.


## Migrations

Migrate the changes into the DB.
```
PS C:\Users\###\tutorial> py manage.py startapp blog
PS C:\Users\###\tutorial> py manage.py makemigrations
Migrations for 'blog':
  blog\migrations\0001_initial.py
    - Create model Blog
    - Create model Post
PS C:\Users\###\tutorial> py manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, blog, contenttypes, sessions
Running migrations:
  Applying blog.0001_initial... OK
```

## Database shell

Now let's run the DB shell and add some data:
```
>>> from blog.models import Blog, Post
>>> blog = Blog(blog_title="My blog")
>>> blog.save()
>>> blog = Blog(blog_title="My second blog")
>>> blog.save()
>>> Blog.objects.all()
<QuerySet [<Blog: My blog>, <Blog: My second blog>]>
```
As we can see our data got added to the database.
