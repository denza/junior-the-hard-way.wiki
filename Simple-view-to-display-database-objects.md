# Views

A view is a function that we use to return some html. Every view is connected to an URL, when the user requests a certain URL the view function (or  class) returns some sort of html. We can also create a template and pass down arguments to it.

First thing that we have to do is update our main 'url.py' file:

```
urlpatterns = [
 path('admin/', admin.site.urls),
 path('',include('blogapp.urls')), <----- add this
]
```