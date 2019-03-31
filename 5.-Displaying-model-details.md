# Intro

Now that we have successfully displayed the titles of our blogs on our home page, now we will create a detail page to display it's id and title. 

***

## Detail URL

To display the details of our models first we need to be able to find the object we want to display. Because of that we need to have an URL which takes the ID of our object so that we later can use it to fetch it from the database.

Add this into our apps `urls.py` file:

`path('blog/<pk>', views.DetailView.as_view(), name="detail"),`

To capture data from our url we need to put it inside angle brackets. In our case the variable that we are going to catch has the name `pk` which stand for primary key.

## Detail View

Now we need to create a view which will return the specified object.

```
class DetailView(View):
    def get(self,request,**kwargs):
        blog_id = kwargs.get('pk')
        context = {'blog' :  Blog.objects.get(id = blog_id)}
        return render(request, 'detail.html', context)
```

`**kwargs` returns named arguments (dictionary)

When we colecter our arguments we get the value of our argument with the name `pk` and get the blog object whose id equels to that number. After that we specified our template and the data which we are going to use there.

## Detail template

Create a file called `detail.html` inside our templates folder. Write the following HTML: 
```
<h1>This is blog id: {{ blog.id }}</h1>
<h1>Blog name: {{ blog.blog_title }}</h1>
```

## Modifications to our index template

Now all we have to do is create a link which will lead to our detail page.
```
{% for blog in all_blogs %}
    {% comment %} {{blog.blog_title}} Instead of this {% endcomment %}
    <a href="{% url 'blog:detail' blog.id %}">{{blog.blog_title}}</a>  {% comment %} write this line {% endcomment %}
    <br>
{% endfor %}
```

Here we created links for all our listed blogs. We use these symbols `{% %}` to write code inside our templates. 
Now we call the url function to create a link from our blog app (blog is the name we specified in `urls.py`) and detail is the name of our url.
We also pass on the id of our object to the url which we specified before. 

## Homework

After getting this far, try to make related posts to a blog and display them in the details page. This will be the topic of the next page. 