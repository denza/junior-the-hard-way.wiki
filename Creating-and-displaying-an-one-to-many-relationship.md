# Intro

When we have models that relate to one another usually we want to display the related ones when we want to see the details of one of the objects. In our project a blog will have more posts, but a post can only relate to one blog.

## One to many relationship

We already created a Post model where this line is important:

```
blog = models.ForeignKey(Blog, on_delete = models.CASCADE)
```

Here we defined a variable called `blog` that will define our one to many relation.

## Adding some Post objects via DB shell

Related object sets are sets of objects which contain every object that is related to our selected object. In our case a `Blog ` object will have a `post_set` where we can access all the posts that are related to our selected blog.

```
 py manage.py shell
Python 3.7.0 (v3.7.0:1bf9cc5093, Jun 27 2018, 04:06:47) [MSC v.1914 32 bit (Intel)] on win32
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from blog.models import Blog, Post
>>> blog = Blog.objects.get(id=5)
>>> blog
<Blog: My second blog>
>>> a = Post()
>>> a.blog = blog
>>> a.post_title = "My first post"
>>> a.post_text = "My first post text"
>>> a.save()
>>> post
<Post: My first post>
>>> blog.post_set.all()
<QuerySet [<Post: My first post>]>
>>> blog = Blog.objects.get(id=4)
>>> blog
<Blog: My blog>
>>> post = Post()
>>> post.blog = blog
>>> post.post_title = "My first post in this blog"
>>> post.post_text = "My first post text"
>>> post.save()
>>> post
<Post: My first post in this blog>
>>> post = Post()
>>> post.blog = blog
>>> post.post_title = "My second post"
>>> post.post_text = "I like django"
>>> post.save()
>>> post
<Post: My second post>
>>> blog.post_set.all()
<QuerySet [<Post: My first post in this blog>, <Post: My second post>]>
```

Here we added 2 posts to our blog with the id=4, and 1 do the one with id=5

## Customizing our detail view to display related objects

We need to change our detail template to:

```
{% for post in blog.post_set.all %}
    <h2>Post title:{{ post.post_title }} </h2>
    <br>
    <h2>Post text:{{ post.post_text }} </h2>
    <hr>
{% endfor %}
```

Now our detail page will display posts related to our blog.