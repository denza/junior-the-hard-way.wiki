# The task

Make a new Comment and Category model for our application. One post can have many comments, but a comment can only have one post. A category has many blogs, but a blog has only one category. The models should have the following data:
* Category: name, picture (via URL)
* Blog : blog title, creation date, category (fk)
* Post : post title, post text, picture (via URL), tags, creation date
* Comment : comment text and creation date