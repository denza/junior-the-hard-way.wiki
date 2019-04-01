# The task

Make a new Comment and Category model for our application. One post can have many comments, but a comment can only have one post. A category has many blogs, but a blog has only one category. The models should have the following data:
* Category: name, picture (via URL)
* Blog : blog title, creation date, category (fk), picture (via URL)
* Post : post title, post text, picture (via URL), tags, creation date
* Comment : comment text and creation date

After creation of those models, register them on the admin page and add a few objects for each model. 

Also create a details page the posts, where all the post data is displayed, as well as a comment area bellow the post data. In the blog detail page display the category name, the blog picture and related posts.

_Happy coding everyone!_