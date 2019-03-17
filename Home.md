# The demo

Welcome to the junior-the-hard-way wiki!

The following topics will be covered:
* GitHub
* Django
* How to start a Django project
* Models for a simple Blog application
* User authentication and blog authorization
* Enabling comments on posts
* Simple like system (many to many and java script)
* Search for posts and blogs
* Theme implementation 
* Social login

# GitHub


# Django

Installing django:
https://www.youtube.com/watch?v=qgGIqRFvFFk&list=PL6gx4Cwl9DGBlmzzFcLgDhKTTfNLfX1IK
***
Creating a project:
https://www.youtube.com/watch?v=CHjXtRrhqxc&list=PL6gx4Cwl9DGBlmzzFcLgDhKTTfNLfX1IK&index=2
***
Basic overview of an app:
https://www.youtube.com/watch?v=lcD0CDurxas&list=PL6gx4Cwl9DGBlmzzFcLgDhKTTfNLfX1IK&index=4

# Models for a simple Blog application

To implement models first we need to set up our database and learn about migrations.
This is covered in tutorials 6-10:
https://www.youtube.com/playlist?list=PL6gx4Cwl9DGBlmzzFcLgDhKTTfNLfX1IK

It is also recommended to create an admin page because we can view all our data there, as well as change it without the API. How to create one is covered in the 11th tutorial of the link above.

For our application we are going to create two models at the moment:
* Blog model
* Post model

To define or models we should write something like this in the models.py file of our app:

```
class Blog(models.Model):
    blog_title = models.CharField(max_length = 50) 
    creation_date = models.DateTimeField(auto_now_add = True)
```




`class Post(models.Model):`
    `user = models.ForeignKey(User, on_delete = models.CASCADE) `
    `blog = models.ForeignKey(Blog, on_delete = models.CASCADE)`
    `likes = models.ManyToManyField(User, related_name="post_likes", blank=True)`
    `post_title = models.CharField(max_length = 50)`
    `post_text = models.TextField()`
    `tags = TaggableManager()`
    `picture = models.FileField(null=True, blank=True)`
    `creation_date = models.DateTimeField(auto_now_add = True)`


