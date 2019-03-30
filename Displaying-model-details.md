# Intro

Now that we have successfully displayed the titles of our blogs on our home page, now we will create a detail page to display it's id and title. 

***

# Detail url

To display the details of our models first we need to be able to find the object we want to display. Because of that we need to have an URL which takes the ID of our object so that we later can use it to fetch it from the database.

` #detail page
    path('blog/<pk>', views.DetailView.as_view(), name="detail"),`