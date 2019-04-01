# Intro

If the user specifies a `pk` inside our link that is not valid, which means that a blog with that id doesn't exists, we can raise a 404 error. 

## How to raise a HTTP 404 error

We need to import Http404:

```from django.http import Http404```

Then we change our detail view to this:

```
class DetailView(View):
    def get(self,request,**kwargs):
        blog_id = kwargs.get('pk')
        try:
            blog = Blog.objects.get(id = blog_id)
        except:
            raise Http404("Blog doesn't exist")

        context = {'blog' :  blog}
        return render(request, 'detail.html', context)
```

Here we try to get a blog object with the specified id, but if there is an exception, the HTTP 404 error is raised with the message we specified.


## HTTP 404 error shortcut

We need to import `get_object_or_404`:

```from django.shortcuts import render, get_object_or_404```

Then we change our detail view:

```
class DetailView(View):
    def get(self,request,**kwargs):
        blog_id = kwargs.get('pk')
        blog = get_object_or_404(Blog, pk = blog_id)
        context = {'blog' :  blog}
        return render(request, 'detail.html', context)
```

Now if we don't find a Blog object with the specified pk it will throw a 404 error.
