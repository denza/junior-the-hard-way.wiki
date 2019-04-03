# Intro
A view is a method that we use to return some html. Every view is connected to an URL, when the user requests a certain URL the view method (or  class) returns some sort of html. We can also create a template and pass down arguments to it.

## URLs

First thing that we have to do is update our main `urls.py` file:

```
from django.urls import path, include <----- add these imports

urlpatterns = [
 path('admin/', admin.site.urls),
 path('',include('blog.urls')), <----- add this
]
```

Next we need to create a file in our project app called `urls.py`:
```
from django.urls import path, include
from . import views

app_name = "blog"

urlpatterns = [
    #home page
    path('', views.IndexView.as_view(), name = "index"),
]
```

## Views

Next we are going to create our view in the `views.py` file in the blog application folder:

```
from django.shortcuts import render
from .models import Blog
from django.views import View

class IndexView(View):
    def get(self, request):
        context = { 'all_blogs' : Blog.objects.all}
        return render(request, 'index.html', context )
```   

We are defining the get method of the request. We need to pass our data to the view for witch we are going to use python dictionary. We defined it's name as `context`, and inside the template that we will create we can access the blog objects via the `all_blogs` variable.

We pass three parameters to our render method which is the request, the location of the template which we are going to use and the data needed to fill the template.


## Template

Now all we have to do is create a HTML template do display our data. We will create a folder named templates (Django looks for templates in this folder) in our app folder and there we will create our `index.html` file.

```
{% for blog in all_blogs %}
    {{blog.blog_title}}
    <br>
{% endfor %}
```

After launching the server (eith this command `py manage.py runserver`) and going to `http://localhost:8000/` it should display this:
```
My blog 
My second blog 
```

