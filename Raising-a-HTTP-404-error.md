# Intro

If the user specifies a `pk` inside our link that is not valid, which means that a blog with that id doesn't exists, we can raise a 404 error. 

## How to raise a HTTP 404 error

We need to import `get_object_or_404`:

```from django.shortcuts import render, get_object_or_404```