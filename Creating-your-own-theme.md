# This tutorial is still work in progress

# Requirements

You should know basic HTML, CSS, and a little of the <a href="https://tera.netlify.app/">Tera templating language</a>.

# File structure

Let's start by coming up with a neat name for our theme -- let's call it *blogger*.

Create a new directory called `blogger` (or your own name respectively) and create the following sub-directories: `partials`, `archetypes`, and `assets` so that the file structure looks like this:

```
blogger/
├─ archetypes/
├─ assets/
├─ partials/
```

We'll explain what each directory is for in just a moment. But first, create a file `index.html` inside your `blogger` directory.
`index.html` is the index page of your theme (or later site). It's the very first page users see when loading your page. Make sure the file is inside the `blogger` directory, not any of the sub-directories.

It should look like this: 

```
blogger/
├─ archetypes/
├─ assets/
├─ partials/
index.html
```

Let's have a look at our file structure now. This file structure is required to be understood by raptr and cannot be changed. Inside the three sub-directories, you can have any file you want, but we'll cover that later. First, you need to understand what each directory is for:

* `blogger` (root-directory) - this should be obvious. It's the name of your theme and encapsulates all required files for it to work and look awesome
* `archetypes` - includes a template that tells raptr what meta information a blog post should have. More on that later
* `partials` - contains single re-usable parts that your theme consists of. These parts are a mixture of HTML and Tera and make it easy to have a modular approach to organizing your theme code. We'll cover them in no time
* `assets` - holds all required assets your theme needs to look appealing. CSS, images, JavaScript, SVGs -- you name it

# Writing the required markup

Now that we have a fitting file structure, let's provide a shell for our theme with HTML. Just like with normal websites, but with the extra flavor of a little Tera for handling simple logic in our markup files and keeping our codebase tidy by splitting the code into multiple files. 

As the index page is the first thing your users see when loading your site, let's fill the `index.html` file inside the root-directory with life:

index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>blgger showcase</title>
</head>
<body>
    Hi, this is blogger! A awesome looking raptr theme with blog support
</body>
</html>
```

That's actually already enough to have raptr satisfied -- so if you just want to build a static one-pager, congratulations you built your first raptr theme! 

But if you want to get the maximum out of raptrs theming capabilities, stay tuned. We're not done yet.