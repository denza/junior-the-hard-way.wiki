# Views and URLs

A view is a function that we use to return some html. Every view is connected to an URL, when the user requests a certain URL the view function (or  class) returns some sort of html. We can also create a template and pass down arguments to it.

First thing that we have to do is update our main `urls.py` file:

```
from django.urls import path, include <----- add these imports

urlpatterns = [
 path('admin/', admin.site.urls),
 path('',include('blogapp.urls')), <----- add this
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

Next we are going to create our view in the `views.py` file in the blog application folder:

```
from django.shortcuts import render
from models import Blog
from django.views import View

class IndexView(View):
    def get(self, request):
        context = { 'all_blogs' : Blog.objects.all}
        return render(request, 'blogapp/index.html', context )
```   


